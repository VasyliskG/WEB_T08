# Практична робота № 8

## Тема: Моделювання зв'язків між сутностями та керування міграціями

## Варіант

**Варіант 1**: гаджети (`GadgetEntity`). Проєкт продовжує практичну роботу № 7. Автосинхронізацію `synchronize: true` вимкнено, схема БД версіонується міграціями TypeORM CLI. Додано три типи зв'язків:

| Зв'язок | Сутність | Таблиця | Поведінка при видаленні |
|---|---|---|---|
| **M:1 / 1:M** | `BrandEntity` (виробник) | `brands`, FK `gadgets.brand_id` | `ON DELETE SET NULL`: гаджет лишається без бренду |
| **M:N** | `FeatureEntity` (фічі) | `features` + `gadget_features (gadget_id, feature_id)` | `ON DELETE CASCADE` у таблиці зв'язку, `cascade: true` на збереження |
| **1:1** | `WarrantyEntity` (гарантія) | `warranties`, унікальний FK `gadget_id` | `ON DELETE CASCADE`: гарантія видаляється разом із гаджетом |

Колонку `warrantyMonths` з ПР № 7 перенесено з `gadgets` у `warranties.durationMonths`. Міграція `AddWarranty` переносить дані в обидва боки (і в `up`, і в `down`).

```mermaid
erDiagram
    brands ||--o{ gadgets : "1:M (brand_id, SET NULL)"
    gadgets ||--o| warranties : "1:1 (gadget_id, CASCADE)"
    gadgets ||--o{ gadget_features : "M:N"
    features ||--o{ gadget_features : "M:N"

    brands { uuid id PK
             varchar name UK
             varchar country }
    gadgets { uuid id PK
              varchar title
              numeric price
              uuid brand_id FK }
    warranties { uuid id PK
                 int durationMonths
                 text conditions
                 uuid gadget_id FK,UK }
    features { uuid id PK
               varchar name UK }
    gadget_features { uuid gadget_id PK,FK
                      uuid feature_id PK,FK }
```

## Структура

```text
docker-compose.yml                    # postgres:16-alpine, контейнер nest_store_db_t08, порт 5433
.env.example                          # параметри підключення (скопіювати в .env)
requests.http                         # сценарії для REST Client (id підставляються автоматично)
docs/logs/                            # логи міграцій і транзакцій, зняті під час перевірки
src/
├── app.module.ts                     # TypeOrmModule.forRoot({ ...connectionOptions, autoLoadEntities })
├── database/
│   ├── database.config.ts            # спільні параметри з'єднання, synchronize: false
│   ├── data-source.ts                # DataSource для TypeORM CLI
│   └── migrations/
│       ├── 1795773372270-CreateRelations.ts   # brands, gadgets, orders + FK brand_id
│       ├── 1795773442262-AddFeatures.ts       # features + gadget_features
│       └── 1795773484439-AddWarranty.ts       # warranties + перенесення warrantyMonths
├── brands/                           # BrandEntity, GET/POST/DELETE /brands
├── features/                         # FeatureEntity, GET/POST /features
├── warranties/entities/              # WarrantyEntity (власницька сторона 1:1)
├── gadgets/
│   ├── entities/gadget.entity.ts     # @ManyToOne, @ManyToMany + @JoinTable, @OneToOne
│   ├── dto/gadget-aggregate.dto.ts   # агрегат для транзакцій (вкладений WarrantyDto)
│   ├── gadgets.service.ts            # QueryBuilder, DataSource.transaction
│   └── gadgets.controller.ts
├── common/filters/database-exception.filter.ts   # 23505/23503 -> 409 Conflict
├── orders/  shared/  common/         # з ПР № 7
```

## Запуск

```bash
docker compose up -d          # PostgreSQL на localhost:5433
cp .env.example .env
npm install
npm run migration:run         # створення схеми (synchronize вимкнено!)
npm run start:dev
```

Базова адреса: `http://localhost:3000`, порт можна змінити змінною `PORT`. Якщо таблиць немає, сервер не стартує і пише в лог `Таблиці не знайдено. Спочатку виконайте: npm run migration:run`. На порожній базі сервер у транзакціях додає три початкові гаджети з брендами, фічами та гарантіями.

Скрипти міграцій:

| Скрипт | Дія |
|---|---|
| `npm run migration:generate -- src/database/migrations/<Name>` | порівнює сутності зі схемою БД і генерує міграцію |
| `npm run migration:run` | застосовує всі нові міграції |
| `npm run migration:revert` | відкочує останню застосовану міграцію (метод `down`) |
| `npm run migration:show` | показує список міграцій: `[X]` застосована, `[ ]` ні |

## Рівень 1. Data Source, міграції, зв'язок 1:M

- `src/database/data-source.ts`: окремий `DataSource` для CLI. Він запускається через `typeorm-ts-node-commonjs` і обирає glob `*.ts` (з `src/`) або `*.js` (з `dist/`), щоб випадково не підхопити `*.d.ts`.
- `app.module.ts` використовує ті самі параметри з'єднання з `database.config.ts`, `synchronize: false`.
- `GadgetEntity.brand` має `@ManyToOne` + `@JoinColumn({ name: 'brand_id' })`, `BrandEntity.gadgets` має `@OneToMany`. Міграція `CreateRelations` створює FK:

```sql
ALTER TABLE "gadgets" ADD CONSTRAINT "FK_d9a6..." FOREIGN KEY ("brand_id")
  REFERENCES "brands"("id") ON DELETE SET NULL ON UPDATE NO ACTION
```

- `GET /gadgets/:id` викликає `findOne({ where: { id }, relations: { brand: true } })`.

> У TypeORM **1.x** (використовується в проєкті) рядковий синтаксис `relations: ['brand']` з методички більше не підтримується, тому застосовано об'єктний: `relations: { brand: true }`. Поведінка та SQL (`LEFT JOIN brands`) ті самі.

```json
GET /gadgets/c8c2d0b3-3842-4130-996e-07c896d30263
{
  "id": "c8c2d0b3-3842-4130-996e-07c896d30263",
  "title": "Флагманський смартфон",
  "price": 39999,
  "brand": { "id": "aa8c7268-...", "name": "TechCorp", "country": null },
  "brandId": "aa8c7268-..."
}
```

## Рівень 2. Many-to-Many, життєвий цикл міграцій, QueryBuilder

- `@ManyToMany(() => FeatureEntity, ..., { cascade: true })` + `@JoinTable({ name: 'gadget_features', joinColumn: gadget_id, inverseJoinColumn: feature_id })`.
- `cascade: true`: при `POST /gadgets` з `"features": ["5G", "Stylus"]` наявні фічі беруться з БД, а нові передаються як об'єкти без `id`. TypeORM сам виконує `INSERT INTO features` і `INSERT INTO gadget_features`.
- Міграцію `AddFeatures` згенеровано окремо, потім перевірено цикл `run → revert → run` (повний лог: [docs/logs/level2-migrations.log](docs/logs/level2-migrations.log)):

| Крок | Таблиці в БД | Записи в `migrations` |
|---|---|---|
| `migration:run` | `brands, features, gadget_features, gadgets, migrations, orders` | `CreateRelations`, `AddFeatures` |
| `migration:revert` | `brands, gadgets, migrations, orders` | `CreateRelations` |
| `migration:run` | знову 6 таблиць | `CreateRelations`, `AddFeatures` |

Наприкінці виконано повний відкат усіх трьох міграцій до порожньої схеми і повторне застосування ([docs/logs/full-migration-cycle.log](docs/logs/full-migration-cycle.log)). Після цього `migration:generate` відповідає `No changes in database schema were found`, тобто міграції повністю відповідають сутностям.

**Фільтрація** `GET /gadgets?feature=5G&brand=TechCorp&search=...&page=&limit=&sortBy=&order=`:

```ts
// M:1 — INNER JOIN відсікає гаджети інших брендів
qb.innerJoinAndSelect('gadget.brand', 'brand', 'LOWER(brand.name) = LOWER(:brand)', { brand });

// M:N — фільтр за id або назвою фічі; умова в підзапиті, щоб у відповіді
// масив features містив УСІ фічі гаджета, а не лише знайдену
qb.innerJoinAndSelect('gadget.features', 'feature').andWhere((outer) => {
  const sub = outer.subQuery().select('fg.id').from(GadgetEntity, 'fg')
    .innerJoin('fg.features', 'ff')
    .where(byId ? 'ff.id = :feature' : 'LOWER(ff.name) = LOWER(:feature)')
    .getQuery();
  return `gadget.id IN ${sub}`;
}, { feature });
```

Без фільтрів використовується `leftJoinAndSelect`, щоб у видачі лишились гаджети без бренду чи фіч. Усі значення передаються параметрами (`:feature`, `:brand`), а `sortBy` перевіряється через `@IsIn`, тому SQL-ін'єкцій немає.

| Запит | Результат |
|---|---|
| `GET /gadgets?feature=5g` | 1 гаджет `Флагманський смартфон`, `features: [5G, NFC, OLED 120Hz]` |
| `GET /gadgets?feature=OLED 120Hz&brand=techcorp` | `Pro Laptop 16`, `Флагманський смартфон` |
| `GET /gadgets?feature=<uuid фічі ANC>` (фільтр за id) | `Бездротові навушники ANC` |
| `GET /gadgets?brand=SoundWave` | `Бездротові навушники ANC` |

## Рівень 3. One-to-One, транзакції, повний агрегат

- `WarrantyEntity.gadget` має `@OneToOne` + `@JoinColumn({ name: 'gadget_id' })`, `nullable: false`, `onDelete: 'CASCADE'`. TypeORM додає `UNIQUE (gadget_id)`, тож у гаджета не може бути двох гарантій.
- `GET /gadgets/:id/full` за допомогою QueryBuilder одним SQL-запитом підвантажує всі три зв'язки:

```ts
manager.createQueryBuilder(GadgetEntity, 'gadget')
  .leftJoinAndSelect('gadget.brand', 'brand')        // M:1
  .leftJoinAndSelect('gadget.features', 'feature')   // M:N
  .leftJoinAndSelect('gadget.warranty', 'warranty')  // 1:1
  .where('gadget.id = :id', { id })
  .getOne();
```

```json
{
  "id": "c8c2d0b3-3842-4130-996e-07c896d30263",
  "title": "Флагманський смартфон",
  "price": 39999,
  "brand": { "id": "aa8c7268-...", "name": "TechCorp" },
  "features": [
    { "id": "f9dda1cb-...", "name": "5G" },
    { "id": "3648f45d-...", "name": "NFC" },
    { "id": "36b95afe-...", "name": "OLED 120Hz" }
  ],
  "warranty": { "id": "b19d0284-...", "durationMonths": 24, "conditions": "Повна офіційна гарантія виробника" }
}
```

### Транзакції

`POST /gadgets/transactional` (створення) і `PUT /gadgets/:id/transactional` (повна заміна) виконуються в одному `DataSource.transaction(async (manager) => ...)`:

1. знайти або створити бренд за назвою;
2. зберегти гаджет і фічі (нові фічі через `cascade`, рядки `gadget_features`);
3. **бізнес-перевірка після часткового збереження**: `price < 0` → `BadRequestException`;
4. створити, оновити або видалити гарантію (1:1);
5. `simulateFailure: true` → штучна `InternalServerErrorException` уже після збереження всього агрегата.

Будь-який виняток усередині callback-а призводить до `ROLLBACK`. Реальний SQL-лог запиту з від'ємною ціною ([docs/logs/rollback-sql.log](docs/logs/rollback-sql.log)):

```text
query: START TRANSACTION
query: INSERT INTO "brands"(...) VALUES (...) -- PARAMETERS: ["GhostBrand"]
query: INSERT INTO "gadgets"(...) VALUES (...)
query: INSERT INTO "features"(...) VALUES (...) -- PARAMETERS: ["Ghost Feature"]
query: INSERT INTO "gadget_features"("gadget_id", "feature_id") VALUES ($1, $2), ($3, $4)
WARN [GadgetsService] [TX] Від'ємна ціна — виконується ROLLBACK
query: ROLLBACK
LOG [HTTP] POST /gadgets/transactional 400 +31ms
```

```json
{
  "success": false,
  "statusCode": 400,
  "path": "/gadgets/transactional",
  "method": "POST",
  "error": "Bad Request",
  "message": "Ціна не може бути від'ємною. Транзакцію відкочено."
}
```

Кількість рядків у таблицях до і після запитів:

| Подія | gadgets | features | gadget_features | warranties | brands |
|---|---|---|---|---|---|
| Початково | 3 | 6 | 7 | 3 | 2 |
| `price: -100` → 400 | 3 | 6 | 7 | 3 | 2 |
| `simulateFailure: true` → 500 | 3 | 6 | 7 | 3 | 2 |
| Успішний POST → 201 | 4 | 8 | 10 | 4 | 3 |
| `DELETE /gadgets/:id/permanent` → 204 | 3 | 8 | 7 | **3** | 3 |

Останній рядок показує каскад: разом із гаджетом БД сама видалила гарантію та 3 рядки `gadget_features`. Невдалий `PUT` з від'ємною ціною теж нічого не змінює: агрегат лишається в стані після попереднього успішного `PUT`.

## Ендпоінти

| Метод | Шлях | Опис |
|---|---|---|
| GET | `/gadgets` | список: `feature`, `brand`, `search`, `page`, `limit`, `sortBy`, `order` |
| GET | `/gadgets/:id` | гаджет з брендом (`relations`) |
| GET | `/gadgets/:id/full` | повний агрегат (QueryBuilder, 3 зв'язки) |
| POST | `/gadgets` | створення з `brandId` та `features` (cascade) |
| PATCH | `/gadgets/:id` | часткове оновлення, у тому числі заміна списку фіч |
| POST | `/gadgets/transactional` | створення агрегата в транзакції |
| PUT | `/gadgets/:id/transactional` | повна заміна агрегата в транзакції |
| DELETE | `/gadgets/:id` | soft delete |
| PATCH | `/gadgets/:id/restore` | відновлення |
| DELETE | `/gadgets/:id/permanent` | фізичне видалення (ON DELETE CASCADE) |
| GET / POST | `/brands` | бренди зі списком гаджетів / створення (дублікат → 409) |
| GET / DELETE | `/brands/:id` | бренд з гаджетами / видалення (ON DELETE SET NULL) |
| GET / POST | `/features` | фічі зі списком гаджетів / створення |
| GET / POST | `/orders` | з ПР № 7 |

## Скриншоти

### 1. Контейнер PostgreSQL запущено
![docker compose ps](docs/screenshots/01-docker-compose-ps.png)

### 2. Генерація міграції `CreateRelations`
![migration:generate](docs/screenshots/02-migration-generate.png)

### 3. Застосування міграцій (`migration:run`)
![migration:run](docs/screenshots/03-migration-run.png)

### 4. Відкат `migration:revert` і стан таблиць
![migration:revert](docs/screenshots/04-migration-revert.png)

### 5. Повторне застосування і `migration:show`
![migration:show](docs/screenshots/05-migration-show.png)

### 6. Старт сервера та зареєстровані маршрути
![start](docs/screenshots/06-server-start.png)

### 7. `GET /gadgets/:id` з вкладеним брендом
![relations brand](docs/screenshots/07-get-with-brand.png)

### 8. Фільтр `GET /gadgets?feature=5G`
![feature filter](docs/screenshots/08-filter-feature.png)

### 9. Повний агрегат `GET /gadgets/:id/full`
![full aggregate](docs/screenshots/09-full-aggregate.png)

### 10. Успішна транзакція (POST → 201)
![transaction commit](docs/screenshots/10-transaction-commit.png)

### 11. Відкат транзакції (400) і ROLLBACK у логах
![transaction rollback](docs/screenshots/11-transaction-rollback.png)

### 12. SQL-клієнт: після відкату нових рядків немає
![db after rollback](docs/screenshots/12-db-after-rollback.png)

### 13. Каскадне видалення гарантії
![cascade delete](docs/screenshots/13-cascade-delete.png)

## Контрольні питання

1. **Типи зв'язків.** *One-to-Many / Many-to-One* — це один зв'язок, на який дивляться з двох боків: один бренд має багато гаджетів, а кожен гаджет належить одному бренду. FK (`brand_id`) зберігається на боці «багато». *Many-to-Many*: гаджет має багато фіч, і фіча належить багатьом гаджетам. Одним FK таке не виразити, потрібна проміжна таблиця (`gadget_features`). *One-to-One*: кожному гаджету відповідає не більше однієї гарантії. Це FK з обмеженням `UNIQUE`.
2. **`@JoinColumn()`** позначає власницьку сторону зв'язку, тобто таблицю, де фізично лежить колонка зовнішнього ключа, і задає її ім'я (`name: 'brand_id'`). Для `@ManyToOne` він необов'язковий: FK завжди на цьому боці, декоратор лише задає назву колонки. Для `@OneToOne` він обов'язковий рівно на одному боці (у нас у `WarrantyEntity`). Без нього TypeORM не знає, де створювати FK.
3. **`@JoinTable()`** потрібен тому, що зв'язок M:N у реляційній моделі реалізується лише через окрему асоціативну таблицю. Декоратор ставиться на власницькій стороні (`GadgetEntity.features`) і описує цю таблицю: `name` таблиці, `joinColumn` (`gadget_id` → `gadgets.id`) і `inverseJoinColumn` (`feature_id` → `features.id`). У таблиці два FK, складений первинний ключ `(gadget_id, feature_id)`, індекс на кожну колонку і `ON DELETE CASCADE`.
4. **`cascade: true`** змушує `save()` автоматично вставляти або оновлювати пов'язані сутності (у нас нові фічі без `id`). Варіанти: `['insert', 'update', 'remove', 'soft-remove', 'recover']`. Ризики: неявні зміни в інших таблицях, дублікати (нова сутність з наявним `name` → порушення `UNIQUE`), випадкові масові оновлення, а з `'remove'` ще й видалення даних, яких не планували. Через це проєкт спочатку знаходить наявні фічі (`resolveFeatures`) і лише відсутні передає в каскад.
5. **`onDelete`** задає правило FK на рівні БД, коли видаляється батьківський рядок. `CASCADE` видаляє і дочірні рядки (гаджет → його гарантія, рядки `gadget_features`). `SET NULL` залишає дочірні рядки, але обнуляє в них FK (бренд видалено, гаджет лишився з `brand_id = NULL`). Для цього колонка має бути `nullable`. Є ще `RESTRICT` / `NO ACTION`: видалення забороняється, доки існують дочірні рядки.
6. **`synchronize: true` у production** при кожному старті порівнює сутності зі схемою і застосовує зміни без підтвердження. Перейменування поля стає `DROP COLUMN` + `ADD COLUMN`, і дані губляться (як було б із `warrantyMonths`). Зміни не видно в коді, їх не можна переглянути, протестувати чи відкотити, а кілька інстансів можуть одночасно змінювати схему. Міграції дають версіонування схеми в Git, однакову схему на всіх середовищах, контрольований порядок змін, відкат (`down`) і можливість дописати перенесення даних (як в `AddWarranty`).
7. **`migration:revert`** читає з таблиці `migrations` останній застосований запис (з найбільшим `id`), знаходить клас міграції з тим самим іменем, виконує його метод `down()` у транзакції і видаляє запис із `migrations`. Один виклик відкочує одну міграцію, тому для відкату кількох команду повторюють. Відкат коректний настільки, наскільки коректно написано `down()`.
8. **QueryBuilder краще за `find()`**, коли потрібні: динамічні умови (фільтри додаються залежно від параметрів), фільтр за полем зв'язаної таблиці без зміни складу вибраних даних (підзапит у `?feature=`), різні типи JOIN (`inner` чи `left`), підзапити, агрегати (`COUNT`, `GROUP BY`, `HAVING`), складні `OR`/`ILIKE`/`LOWER()`, вибірка лише потрібних колонок, виклики функцій СУБД. `find()` зручніший для простих вибірок за рівністю полів.
9. **ACID.** *Atomicity*: усі операції транзакції виконуються повністю або не виконуються зовсім. *Consistency*: БД переходить з одного коректного стану в інший, обмеження (FK, UNIQUE) не порушуються. *Isolation*: паралельні транзакції не бачать проміжних змін одна одної. *Durability*: після `COMMIT` дані збережені навіть у разі збою. `DataSource.transaction(cb)` бере окреме з'єднання з пулу (`QueryRunner`), виконує `START TRANSACTION` і передає в callback `EntityManager`, прив'язаний до цього з'єднання. Якщо callback завершився успішно, виконується `COMMIT`. Якщо він кинув виняток, виконується `ROLLBACK` і виняток передається далі (до фільтра → HTTP 400/500). Тому всі запити всередині мають іти через переданий `manager`, а не через інжектований репозиторій: інакше вони підуть іншим з'єднанням поза транзакцією.
