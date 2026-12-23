# 05 --- Power BI Dashboard

## Executive Overview

The report's Executive Overview page presents five headline KPI cards:

1.  Total Trips
2.  Total Trip Fares
3.  Average Trip Fare
4.  Total Customers
5.  Total Distance (KM)

## Supporting visuals

  ---------------------------------------------------------------------------------
  Visual                  Fields / measure                  Purpose
  ----------------------- --------------------------------- -----------------------
  Monthly Trips Trend     `DimDate[Year Month]`,            Shows trip volume over
                          `[Total Trips]`                   time

  Monthly Trip Fares      `DimDate[Year Month]`,            Shows trip fares over
  Trend                   `[Total Trip Fares]`              time

  Payment Status          `FactPayments[payment_status]`,   Compares
  Distribution            `[Total Payment Attempts]`        payment-attempt
                                                            outcomes

  Trip Fares by Vehicle   `DimVehicles[vehicle_type]`,      Compares trip fares by
  Type                    `[Total Trip Fares]`              vehicle type

  Detail table            Supporting measures               Provides a numeric
                                                            validation/detail view
  ---------------------------------------------------------------------------------

## Theme

The report uses a forest-green palette:

  Color                Hex
  -------------------- -----------
  Deep green           `#1B4332`
  Medium green         `#4B6F44`
  Sage green           `#8FA876`
  Light sage           `#C8D5A9`
  Dark neutral green   `#2D3B2D`
  Muted green          `#6B8E5A`

Theme file: `power-bi/Transportation_Analytics_Theme.json`.

## Design principles

-   Keep KPI cards visually consistent.
-   Use clear titles and readable labels.
-   Keep chart axes chronological.
-   Avoid unnecessary borders and visual effects.
-   Use consistent number formats and units.
-   Ensure the report remains readable at the intended page size.

## Screenshots

Add the final screenshots to the repository:

-   `screenshots/executive-overview.png`
-   `screenshots/data-model.png`
-   `screenshots/dashboard-details.png`

Update this document with actual page names, slicers, tooltips, and
interactions if additional report pages or features are added.
