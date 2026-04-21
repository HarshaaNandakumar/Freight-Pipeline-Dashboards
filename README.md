# Freight Pipeline Dashboards

> Two Power BI dashboards built for freight forwarding sales & operations teams: a **Revenue & Gross Profit** tracker segmented by commercial category, and a **Sales Pipeline** view covering verticals, lanes, and customer concentration.

![Power BI](https://img.shields.io/badge/Power_BI-dashboard-F2C811)
![DAX](https://img.shields.io/badge/DAX-12_measures-5B3E96)
![Status](https://img.shields.io/badge/status-production--ready-success)

---

## The problem

Branch managers in freight forwarding typically get their performance data from three places: their TMS for operational data, their CRM for commercial data, and an Excel file someone emails around on Monday. Nothing is joined, nothing is live, and nothing answers the questions leadership actually asks:

- *"Which employees are driving Commercial vs Non-Commercial revenue this quarter?"*
- *"Which lanes are our volume concentrated in, and where are we exposed?"*
- *"What's in the sales pipeline, and who's blocking conversion?"*

The Monday email never answers any of these in fewer than three follow-up questions.

## The dashboards

Two connected Power BI reports that replace the Monday email:

### 1 · Revenue & GP Dashboard

![Revenue Dashboard](./assets/revenue_dashboard.png)

Answers: *"How did we perform, by whom, in what category?"*

- **KPI cards** — Revenue and GP in both USD and INR (dual-currency is important for branches that book in INR but report to HQ in USD)
- **Commercial vs Non-Commercial split** — via bar charts and matched donut charts; the comparison is the story
- **Per-employee performance table** — sortable by any metric, shows which individuals are driving which categories
- **Slicers** — Week and Employee for on-the-fly filtering

### 2 · Sales Pipeline Dashboard

![Sales Dashboard](./assets/sales_dashboard.png)

Answers: *"What's coming, where, with whom, and in what state?"*

- **KPI cards** — Total Revenue Potential (INR) and total Volume (MT/TEU/Shipments per month)
- **Revenue by Vertical** — donut breakdown by industry (Machinery, Electronics, Auto Parts, Engineering, Pharma, Leather, Hightech, Chemicals, Metal, Solar)
- **Lane-wise Volume** — horizontal bar chart; the leading lane (China) is ~40% of total volume, a concentration signal worth a conversation
- **Customer-wise Revenue** — donut showing customer concentration; top-10 customers vs long tail
- **Pipeline detail table** — every opportunity with conversion status (Converted / Quoted / Nominated / Next week / 1 month)
- **Slicers** — Week, Owner, Customer, Conversion state

## Data model

Both dashboards share a star schema centered on a single fact table:

```
                    ┌────────────────┐
                    │  DimEmployee   │
                    │  EmployeeID    │
                    │  Name          │
                    │  Category      │
                    └────────┬───────┘
                             │
                ┌────────────┴─────────────┐
                │                          │
    ┌───────────▼──────┐         ┌─────────▼──────────┐
    │   FactRevenue    │         │   FactPipeline     │
    │  Date            │         │  OpportunityID     │
    │  EmployeeID      │         │  CustomerID        │
    │  CustomerID      │         │  OwnerID           │
    │  Revenue_INR     │         │  Vertical          │
    │  Revenue_USD     │         │  Lane              │
    │  GP_INR          │         │  RevenuePotential  │
    │  GP_USD          │         │  Volume            │
    │  Category        │         │  ConversionStage   │
    └──────────────────┘         └────────────────────┘
                │                          │
                └────────────┬─────────────┘
                             │
                    ┌────────▼───────┐
                    │   DimCustomer  │
                    │  CustomerID    │
                    │  Name          │
                    │  Vertical      │
                    └────────────────┘
                             │
                    ┌────────▼───────┐
                    │    DimDate     │
                    │  Date          │
                    │  Week          │
                    │  Month         │
                    │  Quarter       │
                    └────────────────┘
```

See [`docs/DATA_MODEL.md`](./docs/DATA_MODEL.md) for full column definitions and relationship cardinality.

## DAX measures

The two dashboards run on **12 core measures** — simple enough to read, correct enough to trust. The highlights:

| Measure | What it computes |
|---|---|
| `Total Revenue USD` | Sum of `Revenue_USD` across the filter context |
| `Total GP USD` | Sum of `GP_USD` across the filter context |
| `Commercial Revenue` | Revenue filtered to Category = "Commercial" using `CALCULATE` |
| `GP Margin %` | `Total GP USD / Total Revenue USD` — the measure every commercial meeting ends up discussing |
| `Lane Volume` | Sum of `Volume` in the pipeline fact table, filterable by lane |
| `Customer Revenue Share %` | Customer's revenue as % of total (using `ALL` to strip the customer filter from the denominator) |
| `Top N Customers Revenue` | Top-N revenue by customer, using `TOPN` and `VALUES` |

Full annotated list in [`dax/MEASURES.md`](./dax/MEASURES.md). Every measure has: the formula, what it answers, and where it's used on which dashboard.

## Repo contents

```
freight-pipeline-dashboards/
├── README.md                            ← you are here
├── assets/
│   ├── revenue_dashboard.png            ← full screenshot, Revenue dashboard
│   └── sales_dashboard.png              ← full screenshot, Sales Pipeline dashboard
├── dax/
│   └── MEASURES.md                      ← all 12 DAX measures explained
├── docs/
│   ├── DATA_MODEL.md                    ← tables, columns, relationships
│   └── DESIGN_DECISIONS.md              ← why dark theme, why amber, why these visuals
└── sample-data/
    ├── fact_revenue.csv                 ← 200 rows of fabricated shipment revenue data
    ├── fact_pipeline.csv                ← 50 rows of fabricated pipeline opportunities
    ├── dim_employee.csv                 ← 10 anonymized employees
    ├── dim_customer.csv                 ← 30 generic customers
    └── dim_date.csv                     ← date dimension (2024–2026)
```

## How to reproduce

1. Open Power BI Desktop
2. **Get Data → Text/CSV** — load all 5 files from `sample-data/`
3. In the Model view, create relationships:
   - `FactRevenue[EmployeeID]` → `DimEmployee[EmployeeID]`
   - `FactRevenue[CustomerID]` → `DimCustomer[CustomerID]`
   - `FactRevenue[Date]` → `DimDate[Date]`
   - `FactPipeline[CustomerID]` → `DimCustomer[CustomerID]`
   - `FactPipeline[OwnerID]` → `DimEmployee[EmployeeID]`
4. Create the measures listed in [`dax/MEASURES.md`](./dax/MEASURES.md)
5. Build visuals matching the screenshots (layout instructions in [`docs/DATA_MODEL.md`](./docs/DATA_MODEL.md))

Takes ~45 minutes end-to-end if you already know Power BI; ~2 hours if you're following along to learn.

## Outcomes in production

When deployed on a freight forwarding branch:

- **Single source of truth** — branch managers stopped asking for the Monday email within a week of rollout
- **Per-employee drill-through** — enabled mid-cycle course corrections (e.g., spotted an under-performer trending down in week 3 rather than end of month)
- **Lane concentration visibility** — surfaced a 40%+ dependency on a single origin lane, triggering a deliberate diversification push into adjacent lanes
- **Pipeline hygiene** — the Converted/Quoted/Nominated split made stale opportunities visible; the pipeline sheet stopped bloating with zombie entries

## Case study context

Both dashboards were built and deployed during my role as Strategic Account & Analytics Manager at a global freight forwarding company. All customer names, employee names, and revenue figures in this repo have been anonymized or fabricated; the design, data model, measure library, and insights are original.

---

<sub>Part of my [supply chain analytics portfolio](https://harshaanandakumar.github.io) · Built by [Harshaa Nandakumar](https://www.linkedin.com/in/harshaanandakumar/)</sub>
