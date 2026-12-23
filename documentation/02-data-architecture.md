# 02 --- Data Architecture

## Confirmed reporting flow

``` text
Azure Databricks — Gold schema
             |
             | Power BI connection
             v
Power BI semantic model
             |
             v
Executive Overview report
```

The Power BI model consumes tables from the Databricks Gold layer. The
documented flow intentionally starts at this layer; upstream source
systems and ETL/ELT processing should be added only after confirming the
actual implementation.

## Databricks objects

The working dataset is associated with:

-   Catalog: `pysparkdbt`
-   Schema: `gold`

The model includes trip, payment, customer, driver, and vehicle tables.
Do not publish workspace hostnames, warehouse identifiers, credentials,
tokens, or other private connection settings.

## Power BI layer

Power BI contains:

1.  A semantic model with fact and dimension tables.
2.  A dedicated `_Measures` table for DAX calculations.
3.  An executive report page containing KPI cards, trend charts, a
    payment-status chart, a vehicle-type comparison, and a detail table.

## Refresh and connectivity

The report has been developed using a Databricks SQL Warehouse
connection. Confirm the final connection mode, gateway requirements,
refresh schedule, and service configuration in the actual deployment
before documenting them as production capabilities.

## Future documentation

Add the following when verified:

-   Upstream source systems and data ownership.
-   Ingestion and transformation processes.
-   Job orchestration and schedules.
-   Data quality checks and reconciliation rules.
-   Power BI refresh configuration and deployment process.
