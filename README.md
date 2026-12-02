# Royal Vision Advertising: Job Profitability Dashboard (Power BI)

**Level:** Intermediate · **Tools:** Power BI Desktop, Power Query, DAX

A profitability and delivery dashboard for a UAE printing and signage business. It shows margin by service, on-time delivery and the clients with unpaid invoices.

> **Data note:** The data is synthetic practice data generated for learning. It is not real company data.

![Dashboard](https://github.com/Sangeerthana-sudo/royal-vision-job-profitability/blob/main/Royalvision.png)

## Business questions
1. What are profit and margin by service and by client industry?
2. What share of jobs is delivered by the due date?
3. How much money is stuck in Pending or Overdue invoices, and which clients owe it?

## Key results
| KPI | Value |
|-----|-------|
| Revenue | about 5.61M AED |
| Profit | about 1.65M AED |
| Margin | about 29.4% |
| On-time delivery | about 53.3% |
| Overdue payments | about 1.06M AED |

The low on-time rate is the main operational problem the data shows.

## Dataset (`data/`)
| File | Rows | Columns |
|------|------|---------|
| p2_jobs.csv | 1,800 | JobID, OrderDate, ClientID, Service, Cost_AED, Price_AED, DueDate, DeliveredDate, PaymentStatus (Paid / Pending / Overdue) |
| p2_clients.csv | 80 | ClientID, ClientName, Emirate, Industry |
| p2_services.csv | 8 | Service, CostFloor_AED, CostCeil_AED |

## Method
1. **Load** the three CSV files with Power Query.
2. **Clean and add columns:** set types, then add custom columns:
   - `Profit_AED = [Price_AED] - [Cost_AED]`
   - `OnTime = if [DeliveredDate] <= [DueDate] then 1 else 0`
   - `DaysLate = Duration.Days([DeliveredDate] - [DueDate])`
3. **Model:** Jobs linked to Clients, Services and a Date table (many-to-one, single direction).
4. **Measures:**
```
Revenue = SUM(Jobs[Price_AED])
Profit = [Revenue] - SUM(Jobs[Cost_AED])
Margin % = DIVIDE([Profit], [Revenue])
On-Time % = DIVIDE(SUM(Jobs[OnTime]), COUNTROWS(Jobs))
Overdue Payments = CALCULATE([Revenue], Jobs[PaymentStatus] = "Overdue")
Unpaid Value = CALCULATE([Revenue], Jobs[PaymentStatus] <> "Paid")
```
5. **Visuals:** 5 KPI cards, monthly profit line, margin % by service, profit by industry with drill-down to client, top 6 unpaid clients, slicers, red/green conditional formatting on On-Time %.

## Skills demonstrated
Custom columns in Power Query · margin and on-time KPIs · conditional formatting · drill-down · Top N filtering

## How to open
1. Install [Power BI Desktop]() (free, Windows).
2. Open `Project2_RoyalVision.pbix`.(https://github.com/Sangeerthana-sudo/royal-vision-job-profitability/blob/main/royalvision.pbix)
3. If a data-source error appears: Home > Transform data > Data source settings > Change Source, and point to the `data/` folder.

## Repository structure
```
├── README.md
├── Project2_RoyalVision.pbix
├── images/dashboard.png
└── data/
```
