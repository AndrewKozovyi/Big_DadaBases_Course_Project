# Сховище даних RentalDW

Сховище за схемою «зірка»: 5 вимірів (SCD1 і SCD2), 3 таблиці фактів і таблиці аудиту ETL. Заповнюється SSIS-пакетом з бази `Rental`.

## Створення

| № | Скрипт | Що робить |
|---|---|---|
| 1 | `CREATE_DW_DATABASE.sql` | База `RentalDW` |
| 2 | `CREATE_DW_TABLES.sql` | Виміри, факти, staging, журнали (видаляє наявні таблиці) |
| 3 | `CREATE_DW_PROCEDURES.sql` | Процедури ETL і `vw_ETL_RunSummary` |
| 4 | `INSERT_DW_REFERENCE.sql` | Державні свята 2021–2027 |
| 5 | `CREATE_DW_REPORT_OBJECTS.sql` | Об'єкти для звітів SSRS: `vw_ContractInfo`, `fn_PremisesStateOnDate`, індекси |

Далі запускається пакет із [`../SSIS_Projects`](../SSIS_Projects/).

## Інше

- `CLEAR_DW_DATA.sql` — очистити дані перед повторним FULL-завантаженням.
- `ETL_REPORTS.sql` — журнал запусків, кількість рядків, помилки, звірка з OLTP.
