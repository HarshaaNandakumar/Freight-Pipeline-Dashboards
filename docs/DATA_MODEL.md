# Data Model

Full column definitions for each table, relationship cardinalities, and the reasoning behind the schema choices.

---

## Tables

### FactRevenue — *actual shipment revenue*

One row per shipment invoice. The grain is: **one shipment, one customer, one employee, one date, one category**.

| Column | Type | Description |
|---|---|---|
| `Date` | Date | Invoice / booking completion date |
| `EmployeeID` | Integer | FK → DimEmployee |
| `CustomerID` | Integer | FK → DimCustomer |
| `Revenue_INR` | Decimal | Revenue in Indian Rupees |
| `Revenue_USD` | Decimal | Revenue in US Dollars (converted at booking date's rate) |
| `GP_INR` | Decimal | Gross Profit in INR |
| `GP_USD` | Decimal | Gross Profit in USD |
| `Category` | Text | "Commercial" or "Non-Commercial" (derived from employee role, not from the shipment itself) |

### FactPipeline — *opportunities in progress*

One row per sales opportunity. An opportunity may eventually become a shipment (a row in FactRevenue) or may be lost. The two tables deliberately don't share a key — pipeline and revenue are tracked independently so conversion analysis is explicit, not implicit.

| Column | Type | Description |
|---|---|---|
| `OpportunityID` | Integer | Primary key |
| `CustomerID` | Integer | FK → DimCustomer |
| `OwnerID` | Integer | FK → DimEmployee (the sales rep owning the opportunity) |
| `Vertical` | Text | Industry vertical: Machinery, Electronics, Auto Parts, Engineering, Pharma, Leather, Hightech, Chemicals, Metal, Solar |
| `Lane` | Text | Origin → Destination pair, e.g., "China → Chennai" |
| `RevenuePotential` | Decimal | Estimated monthly revenue if the opportunity converts (INR) |
| `Volume` | Integer | Estimated monthly volume (MT, TEU, or shipment count depending on vertical) |
| `ConversionStage` | Text | "Converted", "Quoted", "Nominated", "1 month", "Next week" |
| `LastUpdated` | Date | When the opportunity was last reviewed |

### DimEmployee

| Column | Type | Description |
|---|---|---|
| `EmployeeID` | Integer | Primary key |
| `Name` | Text | Employee display name |
| `Category` | Text | "Commercial" or "Non-Commercial" — determines which bucket their shipments fall into |
| `Role` | Text | "Sales", "KAM", "Operations", etc. |

### DimCustomer

| Column | Type | Description |
|---|---|---|
| `CustomerID` | Integer | Primary key |
| `Name` | Text | Customer display name |
| `Vertical` | Text | Primary industry |
| `Country` | Text | Country of registration |

### DimDate

Standard date dimension. Generated, not sourced.

| Column | Type | Description |
|---|---|---|
| `Date` | Date | Primary key, one row per calendar day |
| `Week` | Integer | ISO week number |
| `WeekYear` | Text | "2026-W03" format |
| `Month` | Integer | 1–12 |
| `MonthName` | Text | "January", etc. |
| `Quarter` | Text | "Q1", "Q2", etc. |
| `Year` | Integer | 2024–2026 |

---

## Relationships

All relationships are **single-direction**, **one-to-many**, filtering from the dimension to the fact.

| From | To | Cardinality | Filter Direction |
|---|---|---|---|
| `DimEmployee[EmployeeID]` | `FactRevenue[EmployeeID]` | 1:∞ | Dim → Fact |
| `DimEmployee[EmployeeID]` | `FactPipeline[OwnerID]` | 1:∞ | Dim → Fact |
| `DimCustomer[CustomerID]` | `FactRevenue[CustomerID]` | 1:∞ | Dim → Fact |
| `DimCustomer[CustomerID]` | `FactPipeline[CustomerID]` | 1:∞ | Dim → Fact |
| `DimDate[Date]` | `FactRevenue[Date]` | 1:∞ | Dim → Fact |
| `DimDate[Date]` | `FactPipeline[LastUpdated]` | 1:∞ | Dim → Fact (inactive; activated via USERELATIONSHIP in specific measures) |

### Why single-direction

Bi-directional filtering feels convenient but introduces ambiguity in a multi-fact model. When a slicer on `DimCustomer` can propagate back through FactRevenue to DimDate and forward to FactPipeline, the result is often a filter chain nobody wanted. Keeping it unidirectional means every filter path is intentional.

### Why two fact tables, not one

Originally I tried combining actual revenue and pipeline opportunities into a single fact with a `Stage` column ("Converted" / "Quoted" / "Nominated"). It fell apart quickly — the grains are different (one row per invoice vs one row per opportunity), the required columns diverge (pipeline has volume estimates, actual revenue has invoice numbers), and the time semantics don't align (an opportunity in pipeline today might convert to a shipment six months from now).

Two fact tables, each clean and single-purpose, scaled better.

### Why the pipeline table doesn't link to a dedicated date dimension

The pipeline is a *current-state* table — each row represents what an opportunity looks like *today*, not its full history. Date-based analysis on pipeline is genuinely rare (you care about "what's in pipeline now," not "what was in pipeline on Jan 7"). The `LastUpdated` column exists for hygiene (spot stale opportunities) rather than for trending.

---

## Visual layout reference

### Revenue & GP Dashboard (1920 × 1080 canvas)

```
┌──────────────┬─────────────────────┬─────────────────────┐
│   Category   │  Revenue by         │  GP by              │
│   selector   │  Category (bar)     │  Category (bar)     │
├──────────────┼─────────────────────┼─────────────────────┤
│  Rev USD     │  Revenue by         │  GP by              │
│  KPI card    │  Category (donut)   │  Category (donut)   │
│  GP USD      │                     │                     │
│  KPI card    │                     │                     │
├──────────────┤                     │                     │
│  Week filter │                     │                     │
│  Employee f. │                     │                     │
├──────────────┤                     │                     │
│  Rev INR     │                     │                     │
│  KPI card    │                     │                     │
│  GP INR      │                     │                     │
│  KPI card    │                     │                     │
├──────────────┴─────────────────────┴─────────────────────┤
│  Employee Performance Table                              │
│  (Name · Category · Rev INR · GP INR · GP USD · Rev USD) │
└──────────────────────────────────────────────────────────┘
```

### Sales Pipeline Dashboard (1920 × 1080 canvas)

```
┌───────────────────────────────────────────────────────────────┐
│  Sales Dashboard · Chennai  (title)                           │
├────────┬────────┬────────┬────────┬──────────┬───────────────┤
│ Week   │ Owner  │ Cust.  │ Conv.  │ Rev Pot. │ Volume        │
│ filter │ filter │ filter │ filter │ KPI      │ KPI           │
├────────┴────────┴────────┼────────┴────────┬─────────────────┤
│ Revenue by Vertical      │ Lane-wise       │ Customer-wise   │
│ (donut + legend)         │ Volume (bars)   │ Revenue (donut) │
├──────────────────────────┴─────────────────┴─────────────────┤
│ Pipeline Detail Table                                        │
│ (Customer · Owner · Lane · Conversion · Remarks · INR · ...)│
└──────────────────────────────────────────────────────────────┘
```
