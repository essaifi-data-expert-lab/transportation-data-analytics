# Transportation Data Analytics

An end-to-end transportation analytics project combining **Databricks** and **Power BI** to transform operational data into actionable business insights.

## Project Overview

This project explores transportation operations through data modeling, analytics and interactive reporting.

The dashboard provides insights into:
- Trip volumes and trends.
- Revenue from trip fares.
- Customer and driver activity.
- Vehicle performance.
- Payment status and payment success rates.

## Technology Stack

| Technology | Purpose |
|---|---|
| Azure Databricks | Data processing and analytics |
| Apache Spark | Large-scale data processing |
| SQL | Data querying and transformation |
| Power BI Desktop | Interactive dashboards |
| DAX | Business measures and KPIs |
| Git / GitHub | Version control |

## Data Model

The Power BI semantic model follows a fact-and-dimension approach.

### Fact tables
- `FactTrips`: Trip-level operational data.
- `FactPayments`: Payment attempts and payment amounts.

### Dimension tables
- `DimCustomers`: Customer information.
- `DimDrivers`: Driver information.
- `DimVehicles`: Vehicle information.
- `DimDate`: Calendar and time intelligence.

### Model relationships

- Customers → Trips
- Drivers → Trips
- Vehicles → Trips
- Trips → Payments
- Date → Trips

## Key Performance Indicators

The Executive Overview currently includes:

| KPI | Description |
|---|---|
| Total Trips | Number of distinct trips |
| Total Trip Fares | Sum of trip fares |
| Average Trip Fare | Average fare per trip |
| Total Customers | Number of customers |
| Total Distance | Distance covered in kilometers |
| Payment Success Rate | Successful payment attempts / total attempts |

## Dashboard

### Executive Overview

The dashboard includes:

- Monthly Trips Trend
- Monthly Trip Fares Trend
- Trip Fares by Vehicle Type
- Payment Status Distribution
- Executive KPI cards

Dashboard screenshots will be added to the `screenshots/` folder.

## Repository Structure

```text
transportation-data-analytics/
├── power-bi/
│   └── Transportation_Data_Analytics.pbix
├── screenshots/
├── documentation/
├── README.md
└── .gitignore
```

## Future Improvements

- Add additional operational dashboards.
- Develop driver and vehicle performance analysis.
- Add geographical transportation analysis.
- Document data transformation pipelines.
- Implement automated data refresh.
- Improve Power BI deployment and version control.

## Author

**Essaifi Data Expert Lab**

GitHub: https://github.com/essaifi-data-expert-lab
