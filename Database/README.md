# База даних Rental (OLTP)

Скрипти створення оперативної бази `Rental`: 8 таблиць у 3НФ, обмеження, індекси, тригери бізнес-правил, функції та процедури.

## Запуск

SSMS, підключення до сервера під `sa`. Скрипти виконуються по черзі (`F5`):

| № | Скрипт | Що робить |
|---|---|---|
| 1 | `CREATE_DATABASE.sql` | База `Rental` |
| 2 | `CREATE_TABLES.sql` | 8 таблиць (видаляє наявні разом з даними) |
| 3 | `CREATE_CONSTRAINTS.sql` | FK, UNIQUE, CHECK, DEFAULT |
| 4 | `CREATE_INDEXES.sql` | 9 індексів |
| 5 | `INSERT_LOOKUPS.sql` | Довідники `TenantType`, `InvoiceStatus` |
| 6 | `CREATE_TRIGGERS.sql` | 3 тригери бізнес-правил |
| 7 | `CREATE_PROCEDURES.sql` | Функції та 11 процедур (операції та звіти) |

Після `CREATE_TABLES.sql` кроки 3–7 треба виконати знову.

Перевірка обмежень і тригерів — `TEST_CONSTRAINTS.sql`: некоректні вставки в транзакції з `ROLLBACK`, очікувані помилки `50001` і `CK_Tenant_Phone`.

Далі — генерація даних: [`../DataGeneration`](../DataGeneration/README.md).
