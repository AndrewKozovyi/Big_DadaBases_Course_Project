# Курсова робота NVBD — Варіант 02 «Оренда приміщень»

Курсова робота з дисципліни «Надвеликі бази даних».

**Тема:** розробка та аналіз надвеликої бази даних з використанням технологій Microsoft SQL Server (SSIS, SSAS, SSRS).

**Студент:** Козовий Андрій, група ПМ-42, НУ «Львівська політехніка».

| Матеріал | Посилання |
|---|---|
| Пояснювальна записка (PDF) | [`Documentation/Звіт_Козовий_Андрій_Михайлович.pdf`](Documentation/Звіт_Козовий_Андрій_Михайлович.pdf) |
| Відеопрезентація (YouTube) | [ placeholder ] |

## Що зроблено

| Етап | Результат |
|---|---|
| 1. База даних | OLTP-база `Rental`: 8 таблиць у 3НФ, CHECK / UNIQUE / FOREIGN KEY, 9 індексів, 3 тригери бізнес-правил, 3 функції, 11 процедур |
| 2. Генерація даних | Власні T-SQL-скрипти: 5 000 приміщень, 50 000 орендарів, 100 000 договорів, 228 336 рахунків, 228 605 платежів. У таблицях фактів 556 941 запис, історія з 01.11.2021 по 22.10.2026 |
| 3. ETL (SSIS) | Сховище `RentalDW` за схемою «зірка»: 5 вимірів (SCD1 і SCD2) і 3 таблиці фактів. Пакет `Rental_ETL.dtsx` з режимами FULL / INCREMENTAL, 9 типами трансформацій, аудитом, обробкою помилок і checkpoint-ами |
| 4. OLAP (SSAS) | Куб «Оренда»: 6 вимірів, 6 груп мір, 22 обчислювані міри (YTD, PY, YoY, MoM, ковзні середні, рейтинги), 3 KPI, 3 перспективи, партиції MOLAP / HOLAP, агрегації |
| 5. Звіти (SSRS) | 7 звітів і 1 підзвіт: таблиці, матриці з drill-down, діаграми, панель керівника. Параметри всіх п'яти типів, drillthrough, кешування, підписка |

## Потік даних

```mermaid
flowchart LR
    G["T-SQL скрипти<br/>генерації даних"] --> R[("Rental<br/>OLTP, 3НФ")]
    R -->|"SSIS: Rental_ETL.dtsx<br/>FULL / INCREMENTAL"| DW[("RentalDW<br/>схема «зірка»")]
    DW -->|"обробка куба"| C{{"SSAS: куб «Оренда»<br/>MOLAP / HOLAP"}}
    DW --> S["SSRS: 7 звітів<br/>localhost/Reports"]
    C --> S
```

## Технології

- SQL Server 2022 Developer: Database Engine, Analysis Services (Multidimensional), Reporting Services
- SQL Server Management Studio 20, SQL Server Profiler
- Visual Studio 2022 з розширеннями Integration Services, Analysis Services і Reporting Services Projects

## Структура репозиторію

```
├── README.md
├── Documentation/
│   ├── Звіт_Козовий_Андрій_Михайлович.pdf
│   └── screenshots/
├── Database/
├── DataGeneration/
├── DataWarehouse/
├── SSIS_Projects/
├── SSAS_Projects/
└── SSRS_Projects/
```

Покрокові інструкції для бази даних і сховища є в README папок `Database`, `DataGeneration` і `DataWarehouse`.

## Порядок запуску

| № | Що зробити | Інструкція |
|---|---|---|
| 1 | Створити базу `Rental`: скрипти `Database/` по черзі | [`Database/README.md`](Database/README.md) |
| 2 | Згенерувати дані: `DataGeneration/00` … `06`, перевірити `05_VERIFY_DATA.sql` | [`DataGeneration/README.md`](DataGeneration/README.md) |
| 3 | Створити сховище `RentalDW`: скрипти `DataWarehouse/` 1–5 | [`DataWarehouse/README.md`](DataWarehouse/README.md) |
| 4 | Запустити пакет `Rental_ETL.dtsx` (`LoadMode` = `FULL`) | [`SSIS_Projects/`](SSIS_Projects/) |
| 5 | Розгорнути й обробити куб (Deploy у Visual Studio) | [`SSAS_Projects/`](SSAS_Projects/) |
| 6 | Опублікувати звіти й налаштувати портал SSRS | [`SSRS_Projects/`](SSRS_Projects/) |

Для перевірки інкрементального ETL після кроку 4 виконайте `DataGeneration/07_INCREMENTAL_TEST_DATA.sql` і запустіть пакет з `LoadMode` = `INCREMENTAL`.

## Скріншоти

### 1. База даних і генерація

Концептуальна ER-діаграма:

![Концептуальна ER-діаграма](Documentation/screenshots/00_er_conceptual.png)

Діаграма бази `Rental` у SSMS:

![Діаграма бази Rental](Documentation/screenshots/01_rental_db_diagram.png)

Кількість записів (`05_VERIFY_DATA.sql`) і перевірка бізнес-правил (`Database/TEST_CONSTRAINTS.sql`):

![Кількість записів](Documentation/screenshots/02_rental_row_counts.png)

![Тест обмежень](Documentation/screenshots/03_constraints_test.png)

### 2. Сховище даних і ETL

Сховище `RentalDW` (схема «зірка»):

![Схема сховища](Documentation/screenshots/04_dw_star_schema.png)

Control Flow пакета `Rental_ETL.dtsx` і Data Flow завантаження `Fact_Invoice`:

![Control Flow](Documentation/screenshots/05_ssis_control_flow.png)

![Data Flow Fact_Invoice](Documentation/screenshots/06_ssis_dataflow_fact_invoice.png)

Журнал запусків ETL, звірка з OLTP та історія SCD2:

![Журнал ETL](Documentation/screenshots/07_etl_audit.png)

![Звірка і SCD2](Documentation/screenshots/08_etl_reconcile_scd2.png)

### 3. OLAP-куб

Data Source View і структура куба:

![DSV](Documentation/screenshots/09_ssas_dsv.png)

![Cube Structure](Documentation/screenshots/12_ssas_cube_structure.png)

Вимір «Приміщення» та його атрибутні зв'язки:

![Вимір Приміщення](Documentation/screenshots/10_ssas_dim_premises.png)

![Attribute Relationships](Documentation/screenshots/11_ssas_attribute_relationships.png)

MDX-скрипт, партиції та MDX-запит з Time Intelligence:

![Calculations](Documentation/screenshots/13_ssas_calculations.png)

![Partitions](Documentation/screenshots/14_ssas_partitions.png)

![MDX Time Intelligence](Documentation/screenshots/15_mdx_time_intelligence.png)

### 4. Звіти SSRS

Звіти на порталі:

![Портал SSRS](Documentation/screenshots/23_ssrs_portal.png)

| Звіт | Скріншот |
|---|---|
| 01 Список орендарів з інформацією про оренду та борги | ![01](Documentation/screenshots/16_ssrs_01_tenants_debts.png) |
| 02 Стан приміщень на певну дату (експорт в Excel) | ![02](Documentation/screenshots/17_ssrs_02_premises_state.png) |
| 03 Довідка орендаря з підзвітом 03a | ![03](Documentation/screenshots/18_ssrs_03_tenant_history.png) |
| 04 Аналіз завантаженості приміщень (експорт у Word) | ![04](Documentation/screenshots/19_ssrs_04_occupancy.png) |
| 05 Фінансовий звіт по орендарях (експорт у PDF) | ![05](Documentation/screenshots/20_ssrs_05_finance.png) |
| 06 Динаміка доходів і платежів | ![06](Documentation/screenshots/21_ssrs_06_dynamics.png) |
| 07 Панель керівника | ![07](Documentation/screenshots/22_ssrs_07_dashboard.png) |

### 5. Продуктивність

Порівняння часу запитів до OLTP і сховища (`SSAS_Projects/PERFORMANCE_TEST.sql`). Час запитів до куба вимірювався в SQL Server Profiler, див. [`SSAS_Projects/PERFORMANCE_TEST.mdx`](SSAS_Projects/PERFORMANCE_TEST.mdx).

![Тест продуктивності](Documentation/screenshots/24_performance_test.png)
