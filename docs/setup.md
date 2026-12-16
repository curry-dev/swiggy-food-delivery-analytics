# Setup

I use the `SANDBOX` database and `ADHOC_WH` warehouse. Run this in a disposable development environment with permission to create warehouses, schemas, streams, tags and masking policies (the latter features may require an appropriate Snowflake edition and grants).

1. Run the creation statements in `code/01 create db + schema.sql` before its sample stage queries.
2. Upload CSVs to `@sandbox.stage_sch.csv_stg` using Snowsight or SnowSQL. Match the case-sensitive paths below.
3. Run the initial-load sections of scripts 02–10 in order. Inspect each stream before consuming it with DML.
4. Run 11 for the date dimension, 12 for the fact table and 13 for KPI views.
5. Create a Streamlit in Snowflake app using `code/14 streamlit.py`. Include pandas, altair and Snowpark in its environment and grant access to the KPI views. The app uses `get_active_session()` and is not a standalone local Streamlit app.
6. Upload delta files in controlled batches and execute the corresponding COPY and MERGE sections. Do not rerun CREATE OR REPLACE statements on existing tables or streams during incremental processing.

| Source folder prefix | Stage subfolder (under initial/ or delta/) |
|---|---|
| 01-location | location |
| 02-restaurant | restaurant |
| 03-customer | customer |
| 04-customer-address | customer-address |
| 05-login-audit | login-audit |
| 06-menu | menu |
| 07-order | orders |
| 08-order-item | order-items |
| 09-delivery-agent | delivery-agent |
| 10-delivery | delivery |

Keep the deliberately malformed and duplicate test files out of normal loads until testing error handling. Use the small initial order-item file for the first run. Review script-specific filenames before uploading delta batches. The scripts are interactive SQL walkthroughs, not a one-command deployment.
