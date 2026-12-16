# Swiggy Food Delivery Analytics

![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?logo=snowflake&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-475569) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)

I worked on this food delivery analytics project to explore how an operational dataset can be turned into a warehouse for revenue reporting. I wanted to handle both the initial load and changes arriving later, without losing the history of customers, restaurants or menu items.

The project uses a Swiggy-style dataset for practice; it is not an official Swiggy system.

## How it works

```mermaid
flowchart TD
    A[Initial and delta CSV files] --> B[Snowflake internal stage]
    B --> C[STAGE_SCH: raw tables]
    C -->|Streams and MERGE| D[CLEAN_SCH: typed tables]
    D -->|Streams and MERGE| E[CONSUMPTION_SCH: dimensions and fact]
    E --> F[Revenue KPI views]
    F --> G[Streamlit dashboard]
    H[COMMON: tags and masking policies] -.-> C
```

![Pipeline architecture](screenshots/flow.png)

I kept the raw tables separate from the cleaned tables so I could trace a record back to its source file. The staging scripts capture file metadata, including the filename, file content key and load timestamps. The clean layer converts raw strings into appropriate types and uses MERGE to handle changes. In the consumption layer, I use SCD Type 2 dimensions to explore historical changes and an order-item fact table for reporting.

## Data model

![Warehouse schema](screenshots/schema.png)

The fact table is intended to have one row per order item and order ID. It contains quantity, price, subtotal and delivery information. The dimensions cover customer, customer address, restaurant, restaurant location, menu, delivery agent and date.

## Data

The `data/` directory contains 34 CSV files across ten source entities. Initial and delta folders include inserts, updates, duplicates and malformed-file test cases. The larger order-item file is about 43 MB. The login audit data is included for exploration but does not have a dedicated transformation script. Use the small order-item initial file first; the larger file is an alternative volume test, not necessarily a consistent full set of matching orders.

## Revenue dashboard

I use Snowpark to query the KPI views from Streamlit, then Pandas and Altair to display the results. The views cover yearly, monthly, daily and day-level revenue as well as restaurant-level revenue. The dashboard includes order counts, average revenue per order and item, maximum order value and top restaurants.

### Initial load

![Initial load](screenshots/initial.png)

### Delta load

![Delta load](screenshots/delta.png)

## Running the project

See [setup](docs/setup.md) for stage paths and execution order, and [pipeline notes](docs/pipeline.md) for the incremental processing details.

## What I would improve next

- Drive fact updates from the union of changed order keys and join against current base tables, rather than requiring matching changes in three streams at once.
- Resolve SCD Type 2 keys using the order timestamp and effective-date range; joining only on natural keys can duplicate facts.
- Add uniqueness checks, rejected-row logging and source-to-target reconciliation.
- Schedule incremental processing with Tasks after separating setup DDL from repeatable DML.
- Apply and test masking policies with dedicated roles; defining policies alone does not enforce them.

## Learning resources

- [Video walkthrough](https://www.youtube.com/watch?v=IktHL33Wgug)
- [Project walkthrough](https://data-engineering-simplified.medium.com/swiggy-end-to-end-data-engineering-project-3f1af55005bf)
