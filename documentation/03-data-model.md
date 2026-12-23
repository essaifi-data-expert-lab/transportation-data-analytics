# 03 --- Data Model

## Overview

The semantic model uses a trip-level fact table, a payment-attempt fact
table, and descriptive dimensions.

## Tables

  -----------------------------------------------------------------------
  Table                   Role                    Description
  ----------------------- ----------------------- -----------------------
  `FactTrips`             Fact                    One row per trip;
                                                  includes trip ID,
                                                  customer, driver,
                                                  vehicle, trip dates,
                                                  distance, and fare.

  `FactPayments`          Fact                    Payment-attempt records
                                                  associated with trips;
                                                  includes amount,
                                                  status, method, and
                                                  transaction time.

  `DimCustomers`          Dimension               Customer descriptive
                                                  attributes.

  `DimDrivers`            Dimension               Driver descriptive
                                                  attributes.

  `DimVehicles`           Dimension               Vehicle attributes such
                                                  as type, make, model,
                                                  and year.

  `DimDate`               Dimension               Calendar attributes
                                                  used for time analysis.

  `_Measures`             Measures                Dedicated home table
                                                  for DAX measures.
  -----------------------------------------------------------------------

## Relationships

The intended relationships are:

  -----------------------------------------------------------------------
  One side          Many side         Key               Expected
                                                        configuration
  ----------------- ----------------- ----------------- -----------------
  `DimCustomers`    `FactTrips`       `customer_id`     One-to-many,
                                                        active, single
                                                        direction

  `DimDrivers`      `FactTrips`       `driver_id`       One-to-many,
                                                        active, single
                                                        direction

  `DimVehicles`     `FactTrips`       `vehicle_id`      One-to-many,
                                                        active, single
                                                        direction

  `DimDate`         `FactTrips`       `Date` →          One-to-many,
                                      `Trip Date`       active, single
                                                        direction

  `FactTrips`       `FactPayments`    `trip_id`         One-to-many
  -----------------------------------------------------------------------

`_Measures` is intentionally disconnected.

## Important modeling considerations

-   `FactTrips` has trip-level grain. Calculate trip fares from
    `FactTrips`, not from a join that repeats trips for multiple payment
    attempts.
-   `FactPayments` has payment-attempt grain. Payment counts and
    payment-status metrics should be calculated from `FactPayments`.
-   Do not automatically create a direct relationship from
    `DimCustomers` to `FactPayments` if it introduces an ambiguous
    filter path through `FactTrips`.
-   Keep filter directions simple and use single-direction relationships
    unless a specific analytical requirement justifies otherwise.
-   Confirm uniqueness of keys on the one side and validate referential
    integrity.

## Validation

Previously observed model counts were 1,000 trips, 200 customers, 50
drivers, 50 vehicles, and 1,000 payment attempts. Revalidate these
figures after refreshing the source data; they are dataset observations,
not guaranteed permanent totals.
