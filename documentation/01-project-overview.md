# 01 --- Project Overview

## Purpose

Transportation Data Analytics is a portfolio project that demonstrates
the preparation of a transportation analytics semantic model and the
presentation of operational and payment indicators in Power BI.

## Analytical scope

The current report focuses on:

-   Trip volume and trip fares
-   Average trip fare and distance
-   Customer, driver, and vehicle counts
-   Monthly trip and fare trends
-   Payment-attempt outcomes
-   Trip fares by vehicle type

## Users and potential use cases

The report is designed as an executive-level overview for users who need
a concise view of transportation activity and payment outcomes. It can
support exploratory analysis, KPI monitoring, and portfolio
demonstrations.

## Technology

-   Azure Databricks: source of the Gold-layer tables used by the
    report.
-   Power BI Desktop: data modeling, DAX calculations, and
    visualization.
-   GitHub: version control and project presentation.

## Current scope and exclusions

The documented scope begins at the Databricks Gold layer and ends at the
Power BI report. Upstream ingestion, orchestration, transformation jobs,
refresh automation, and deployment pipelines are not described here
because their implementation has not yet been verified.

## Data and privacy

Before making the repository public, verify that customer names, email
addresses, phone numbers, driver details, vehicle registration numbers,
and cached data are synthetic or properly anonymized and approved for
publication.
