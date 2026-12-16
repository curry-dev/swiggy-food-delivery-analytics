# Pipeline notes

I split the warehouse into `stage_sch`, `clean_sch`, `consumption_sch` and `common`.

- Staging: CSV ingestion with COPY INTO, text columns and file audit metadata.
- Clean: typed records, streams and MERGE statements.
- Consumption: six business dimensions with SCD Type 2 logic, a date dimension, an order-item fact and revenue views.
- Common: PII tag and string masking policy definitions for governance experiments.

Streams track changes since their offset. A successful DML transaction consuming a stream advances that offset; a SELECT alone does not. For repeatable incremental loads I would keep table creation separate from DML and capture affected business keys before merging facts. I would also test late-arriving records and historical dimension joins to ensure the fact grain stays unique.

The supplied masking policy definitions return fixed redacted strings. For a production design I would explicitly attach policies, configure authorized roles and test access under each role. Masking in Snowflake does not protect CSV files published outside Snowflake.
