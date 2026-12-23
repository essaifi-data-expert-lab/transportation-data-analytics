# 04 --- KPIs and DAX Measures

## Measure definitions

The measures below describe the current semantic model design.

``` dax
Total Trips =
DISTINCTCOUNT(FactTrips[trip_id])

Total Trip Fares =
SUM(FactTrips[fare_amount])

Average Trip Fare =
AVERAGE(FactTrips[fare_amount])

Total Distance (KM) =
SUM(FactTrips[distance_km])

Average Trip Distance (KM) =
AVERAGE(FactTrips[distance_km])

Total Customers =
DISTINCTCOUNT(DimCustomers[customer_id])

Total Drivers =
DISTINCTCOUNT(DimDrivers[driver_id])

Total Vehicles =
DISTINCTCOUNT(DimVehicles[vehicle_id])

Total Payment Attempts =
COUNTROWS(FactPayments)

Successful Payments =
CALCULATE(
    COUNTROWS(FactPayments),
    FactPayments[payment_status] = "Success"
)

Failed Payments =
CALCULATE(
    COUNTROWS(FactPayments),
    FactPayments[payment_status] = "Failed"
)

Pending Payments =
CALCULATE(
    COUNTROWS(FactPayments),
    FactPayments[payment_status] = "Pending"
)

Successful Payment Amount =
CALCULATE(
    SUM(FactPayments[amount]),
    FactPayments[payment_status] = "Success"
)

Payment Success Rate =
DIVIDE(
    [Successful Payments],
    [Total Payment Attempts],
    0
)
```

## Business interpretation

  -----------------------------------------------------------------------
  KPI                                 Meaning
  ----------------------------------- -----------------------------------
  Total Trips                         Number of distinct trips

  Total Trip Fares                    Sum of fares recorded at trip grain

  Average Trip Fare                   Average fare per trip row

  Total Distance (KM)                 Sum of recorded trip distances

  Average Trip Distance (KM)          Average recorded distance per trip

  Total Customers                     Distinct customers in the customer
                                      dimension

  Total Drivers                       Distinct drivers in the driver
                                      dimension

  Total Vehicles                      Distinct vehicles in the vehicle
                                      dimension

  Total Payment Attempts              Number of payment-attempt records

  Successful / Failed / Pending       Number of attempts by payment
  Payments                            status

  Successful Payment Amount           Amount on successful
                                      payment-attempt rows

  Payment Success Rate                Successful attempts divided by all
                                      attempts
  -----------------------------------------------------------------------

## Grain and reconciliation warning

`Total Trip Fares` and `Successful Payment Amount` are not
interchangeable. The first is calculated from trip records; the second
is calculated from successful payment-attempt records. Differences may
arise from payment attempts, partial payments, multiple attempts, or the
dataset's business rules. Do not label successful payment amount as
total revenue unless a validated reconciliation rule supports that
definition.

## Formatting guidance

-   Format fare and payment amounts with an explicit currency only after
    confirming the dataset currency.
-   Format `Payment Success Rate` as a percentage.
-   Use zero decimal places for counts.
-   Use consistent decimal precision for distance and average fare.
