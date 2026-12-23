# Transportation Data Analytics

An end-to-end analytics portfolio project focused on trip operations,
fares, customers, drivers, vehicles, and payment activity.

## Project overview

This project demonstrates how a transportation dataset can be modeled
and analyzed using **Azure Databricks** and **Microsoft Power BI**. The
Power BI report presents operational and financial indicators through an
executive overview.

> **Data note:** The report uses a Databricks Gold-layer dataset.
> Confirm the origin, licensing, and anonymization status of the
> underlying records before publishing this repository publicly.

## Technology stack

-   Azure Databricks --- data platform and SQL warehouse
-   Power BI Desktop --- semantic model and interactive reporting
-   DAX --- analytical measures
-   Git and GitHub --- source control and project documentation
-   Power BI Project (`.pbip`) --- text-based report and semantic-model
    project structure

## Architecture at a glance

``` text
Databricks Gold layer
        |
        v
Power BI semantic model
        |
        v
Executive Overview report
        |
        v
GitHub repository (PBIP, screenshots, documentation)
```

This diagram describes the confirmed reporting flow. Upstream ingestion
and transformation components should be documented once their
implementation is verified.

## Data model

The model contains:

-   `FactTrips` --- trip-level facts, including trip identifiers, dates,
    distance, fares, and foreign keys.
-   `FactPayments` --- payment-attempt facts, including payment status,
    method, amount, and trip reference.
-   `DimCustomers` --- customer attributes.
-   `DimDrivers` --- driver attributes.
-   `DimVehicles` --- vehicle attributes.
-   `DimDate` --- calendar dimension used for time analysis.
-   `_Measures` --- dedicated table for DAX measures.

The intended relationships are one-to-many from dimensions to facts.
`FactTrips` relates to `FactPayments` through `trip_id`. The date
dimension filters trips through `FactTrips[Trip Date]`.

## Executive Overview

The report includes these headline KPIs:

-   Total Trips
-   Total Trip Fares
-   Average Trip Fare
-   Total Customers
-   Total Distance (KM)

It also includes monthly trip and fare trends, payment-status
distribution, trip fares by vehicle type, and a supporting detail table.

## Key measures

  -----------------------------------------------------------------------
  Measure                             Definition
  ----------------------------------- -----------------------------------
  Total Trips                         Distinct count of trip IDs

  Total Trip Fares                    Sum of trip fare amounts

  Average Trip Fare                   Average trip fare

  Total Distance (KM)                 Sum of trip distances

  Average Trip Distance (KM)          Average trip distance

  Total Customers                     Distinct count of customers

  Total Drivers                       Distinct count of drivers

  Total Vehicles                      Distinct count of vehicles

  Total Payment Attempts              Number of payment-attempt rows

  Successful Payments                 Payment attempts with status
                                      `Success`

  Failed Payments                     Payment attempts with status
                                      `Failed`

  Pending Payments                    Payment attempts with status
                                      `Pending`

  Successful Payment Amount           Sum of amounts for successful
                                      payment attempts

  Payment Success Rate                Successful payments divided by all
                                      payment attempts
  -----------------------------------------------------------------------

**Metric interpretation:** `Total Trip Fares` is calculated from
`FactTrips`. `Successful Payment Amount` is calculated from successful
rows in `FactPayments`. They represent different business concepts and
should not be presented as interchangeable revenue measures.

## Repository structure

``` text
transportation-data-analytics/
├── power-bi/
│   ├── Transportation_Data_Analytics.pbix
│   ├── Transportation_Analytics_Theme.json
│   └── Transportation_Data_Analytics_Project/
│       ├── Transportation_Data_Analytics.pbip
│       ├── Transportation_Data_Analytics.Report/
│       └── Transportation_Data_Analytics.SemanticModel/
├── screenshots/
├── documentation/
└── README.md
```

Adjust the project folder name above to match the actual local folder
name.

## Screenshots

Add screenshots to `screenshots/` and link them here once captured:

-   `screenshots/executive-overview.png`
-   `screenshots/data-model.png`
-   `screenshots/dashboard-details.png`

## Getting started

1.  Clone or download this repository.
2.  Open the `.pbip` file from the `power-bi` project folder using Power
    BI Desktop.
3.  Configure or update the Databricks connection if prompted.
4.  Refresh the model if you have authorized access to the source
    workspace.
5.  Review the report pages and model relationships.

Connection details, credentials, tokens, and private workspace
configuration must never be committed to GitHub.

## Documentation

-   [Project overview](documentation/01-project-overview.md)
-   [Data architecture](documentation/02-data-architecture.md)
-   [Data model](documentation/03-data-model.md)
-   [KPIs and DAX measures](documentation/04-kpis-and-measures.md)
-   [Power BI dashboard](documentation/05-power-bi-dashboard.md)
-   [Publishing and security
    checklist](documentation/06-publishing-checklist.md)

## Limitations and next steps

-   Confirm and document the upstream data-generation or ingestion
    process.
-   Add verified data lineage and refresh details.
-   Add screenshots of the final report and model.
-   Validate that all data is synthetic, anonymized, or licensed for
    public sharing.
-   Review PBIP files and cached data before publishing.

## Disclaimer

This is a portfolio and demonstration project. Business definitions and
results should be interpreted in the context of the underlying dataset.
Do not use the report for operational decisions without validating data
quality and metric definitions.
