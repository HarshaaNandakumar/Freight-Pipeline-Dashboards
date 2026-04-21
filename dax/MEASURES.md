# DAX Measures

All 12 measures used across the two dashboards, organized by report. Every measure has: **formula**, **what it answers**, and **where it's used**.

---

## Revenue & GP Dashboard measures

### 1 · Total Revenue USD

```dax
Total Revenue USD =
    SUM ( FactRevenue[Revenue_USD] )
```

Simple sum — the baseline measure everything else derives from. Used in: top-left KPI card, the bar chart, the donut chart, the employee table.

### 2 · Total GP USD

```dax
Total GP USD =
    SUM ( FactRevenue[GP_USD] )
```

Matching simple sum for Gross Profit. Used in: top-right KPI card, GP bar chart, GP donut, employee table.

### 3 · Total Revenue INR

```dax
Total Revenue INR =
    SUM ( FactRevenue[Revenue_INR] )
```

Dual-currency is not optional in an Indian branch reporting to a global HQ. Keeping them as separate measures (rather than multiplying USD by a rate at query time) means the values reconcile exactly with what finance sees in the TMS.

### 4 · Total GP INR

```dax
Total GP INR =
    SUM ( FactRevenue[GP_INR] )
```

### 5 · Commercial Revenue

```dax
Commercial Revenue =
    CALCULATE (
        [Total Revenue USD],
        FactRevenue[Category] = "Commercial"
    )
```

Reuses `[Total Revenue USD]` rather than re-computing from the column — means if we ever change how revenue is summed (e.g., exclude cancellations), we update it in one place.

Used in: the Commercial bar on the "Revenue by Category" chart, implicitly in all Category-filtered visuals.

### 6 · Non-Commercial Revenue

```dax
Non-Commercial Revenue =
    CALCULATE (
        [Total Revenue USD],
        FactRevenue[Category] = "Non-Commercial"
    )
```

Mirrors `Commercial Revenue`. Kept as a separate named measure rather than `Total - Commercial` because it makes the Category-focused visuals easier to read and debug.

### 7 · GP Margin %

```dax
GP Margin % =
    DIVIDE (
        [Total GP USD],
        [Total Revenue USD],
        0
    )
```

Uses `DIVIDE` instead of `/` to handle the zero-revenue edge case cleanly (returns 0 instead of an error). This is the measure every commercial meeting ends up on — if you only ship one measure past "Revenue," ship this one.

### 8 · Category Revenue Share %

```dax
Category Revenue Share % =
    DIVIDE (
        [Total Revenue USD],
        CALCULATE (
            [Total Revenue USD],
            ALL ( FactRevenue[Category] )
        )
    )
```

The percentage shown inside the donut slices. The `ALL ( FactRevenue[Category] )` in the denominator is what makes the donut's 84.73% / 15.27% split work — without it, every slice would show 100%.

Used in: donut chart labels on "Revenue by Category" and "GP by Category".

---

## Sales Pipeline Dashboard measures

### 9 · Total Revenue Potential

```dax
Total Revenue Potential =
    SUM ( FactPipeline[RevenuePotential] )
```

The INR figure shown in the top-right KPI card ("31M"). Sums only the *potential* — what the pipeline could deliver — not what's already booked.

### 10 · Total Volume

```dax
Total Volume =
    SUM ( FactPipeline[Volume] )
```

The "1502" card. Volume here is deliberately unit-agnostic — could be MT, TEU, or shipments depending on the row's vertical. The unit label appears on the card for context; the underlying number is just the sum.

### 11 · Lane Volume %

```dax
Lane Volume % =
    DIVIDE (
        [Total Volume],
        CALCULATE (
            [Total Volume],
            ALL ( FactPipeline[Lane] )
        )
    )
```

Used in the "Lane-wise Volume" bar chart tooltips so hovering over a lane shows "240 shipments — 16% of total." Quick mental concentration check.

### 12 · Customer Revenue Share %

```dax
Customer Revenue Share % =
    DIVIDE (
        [Total Revenue Potential],
        CALCULATE (
            [Total Revenue Potential],
            ALL ( DimCustomer[Name] )
        )
    )
```

Powers the "Customer-wise Revenue" donut. When one customer accounts for >15% of pipeline revenue, that's a concentration risk worth naming in QBR conversations — the donut surfaces it at a glance.

---

## Bonus — measures I considered but didn't ship

A few measures that were prototyped but left out of the production dashboards, with reasoning:

### `Revenue vs Budget %` — not shipped

```dax
-- Would require a FactBudget table not yet available
```

The data exists in finance, but integrating it into the dashboard requires monthly budget data + a reliable pipeline for updates. Scope creep for v1; good candidate for v2.

### `Same-Period-Last-Year Revenue` — not shipped

```dax
SPLY Revenue =
    CALCULATE (
        [Total Revenue USD],
        SAMEPERIODLASTYEAR ( DimDate[Date] )
    )
```

Built it, tested it — but the pilot data was only 6 months deep at deployment so YoY comparisons weren't meaningful yet. Will activate in month 13.

### `Top 5 Customers Revenue` — not shipped

```dax
Top 5 Customers Revenue =
    CALCULATE (
        [Total Revenue Potential],
        TOPN ( 5, VALUES ( DimCustomer[Name] ), [Total Revenue Potential], DESC )
    )
```

Worked correctly but the stakeholder feedback was that showing the full customer donut was more useful than an artificial top-5 cut. The eyes do the top-N filtering naturally.

---

## A note on measure discipline

These 12 measures replaced ~30 calculated columns and ad-hoc visuals that existed in the original Excel-based workflow. The compression is not accidental — the best Power BI reports have *fewer* measures than most people expect, because:

- One measure per concept means changes propagate cleanly
- Measures compose better than columns (measure-on-measure is trivial; column-on-column reshuffles the data model)
- Context transitions (row vs filter context) are easier to reason about when the primitives are small

If a measure here looks almost identical to another (e.g., `Commercial Revenue` and `Non-Commercial Revenue`), the duplication is deliberate — it makes the Category-split visuals readable without nesting `IF` logic or relying on slicer state.
