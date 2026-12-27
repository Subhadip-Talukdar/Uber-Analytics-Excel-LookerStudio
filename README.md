# Uber Data Analytics Dashboard
> **Live Interactive Dashboard:** [View Uber Executive Dashboard on Looker Studio](https://datastudio.google.com/reporting/68a9832e-be33-447b-bfd2-a8cb11f6f22f)
## Introduction
I recently completed an **Uber Data Analytics Dashboard project** focused on transforming raw trip-level data into meaningful business insights.

The project uses a dataset containing **50,000 Uber trip records** and analyzes trip activity across multiple cities, payment methods, ride statuses, fare amounts, and trip characteristics.

The goal was not simply to create charts, but to understand the data from a business perspective and build an interactive dashboard that can help stakeholders monitor ride performance.

## Project Objective
- Analyze Uber trip performance across different cities
- Understand completed, cancelled, and no-show trips
- Analyze fare distribution and average fare
- Compare payment methods
- Analyze trip distance and duration
- Identify city-wise ride patterns
- Build an executive-level dashboard for quick decision-making

## Project Goal
**Raw Data → Cleaning → Analysis → Visualization → Business Insights**

## Repository Structure

```text
Uber-Data-Analytics-Dashboard/
│
├── 📁 Data/
│   └── Uber Dataset.xlsx
│
├── 📁 Dashboard/
│   └── Uber_Dashboard.pdf
│   └── Uber_Dashboard.png
│ 
└── 📄 README.md
```

### Folder Description

| Folder/File | Description |
|---|---|
| `data/` | Contains the original Uber trip dataset used for analysis |
| `dashboard/` | Contains the final Executive Dashboard in PDF format |
| `README.md` | Complete project documentation and analysis |

## Dataset Overview
The dataset contains **50,000 trip records** with fields covering:
- Trip ID
- Driver ID
- Rider ID
- City
- Pickup and drop-off coordinates
- Distance
- Fare amount
- Fare category
- Trip status
- Payment method
- Digital payment indicator
- Pickup and drop-off time
- Trip duration
- Trip result

## Tools & Technologies
- Excel
- Data Cleaning
- Pivot Tables
- Data Analysis
- Looker Studio (Data Studio)
- Dashboard Development
- KPI Analysis
- Business Intelligence
- Data Visualization

## Dashboard Overview
The Executive Dashboard contains:
- KPI cards
- Geographic trip distribution
- City-wise trip distribution
- Fare amount distribution
- Payment method analysis
- City-wise trip status
- Payment method vs. trip status

**Filters:** Payment Method | Status | City

## Key Dashboard Metrics
| Metric | Value |
|---|---:|
| Trips | 50,000 |
| Riders | 38,352 |
| Drivers | 8,963 |
| Cities | 6 |
| Average Distance | 7.01 KM |
| Average Fare | 15.98 |
| Total Fare Amount | 679,684.88 |

## City-Wise Trip Analysis
The dashboard compares:
- New York
- Chicago
- Los Angeles
- Seattle
- Boston
- San Francisco

The visualization shows an approximately equal distribution, with each city representing around **16.7%** of the displayed trip distribution.

## Trip Status Analysis
Trips are categorized into:
- Completed
- Cancelled
- No-Show

The dashboard also provides city-level status information.

## Payment Method Analysis
The project analyzes:
- Card
- Cash
- UPI
- Wallet

Payment methods are connected with trip status for deeper transaction analysis.

## Fare Analysis
The dashboard includes average fare, total fare amount, and fare distribution.

Average fare: **15.98**  
Total fare amount: **679,684.88**

## Conclusions
1. The majority of trips are completed successfully, with an approximately **85% completion rate**.
2. The six cities have relatively balanced trip volumes.
3. Card, Cash, UPI, and Wallet are approximately balanced.
4. Most fares are concentrated in the lower-to-middle range.
5. Cancellations and no-shows represent an important operational opportunity, accounting for approximately **14.9%** of all trips combined.

## Author
**Subhadip Talukdar**

**Excel | SQL | Python | Pandas | NumPy | Matplotlib | Data Visualization | Dashboard Development | Data Analysis** 
