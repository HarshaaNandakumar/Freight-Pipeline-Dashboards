# Design Decisions

Why the dashboards look and work the way they do. The interesting design decisions aren't the obvious ones — they're the trade-offs.

---

## Why dark theme

Most business dashboards default to white. Dark was chosen deliberately here for two reasons:

1. **Reduces glare during long review sessions.** Branch managers review these dashboards multiple times a day, often for extended stretches. A light theme fatigues the eyes faster — a real concern when someone is scanning for anomalies.
2. **Makes KPI amber pop.** The amber used for KPI values, headers, and highlights reads as attention-grabbing against near-black. The same amber on white reads as muddy.

The trade-off: dark themes are harder to print. Mitigation: there's a print-friendly view in Power BI that inverts the palette, used for the monthly board pack.

## Why amber (not blue) for KPIs

The default Power BI palette leads everyone to blue. The problem: blue is the single most overused color in dashboards. When every metric is blue, nothing is.

Amber was picked because:
- It contrasts against the dark background
- It reads as "pay attention here" without reading as alarming (red would)
- It pairs naturally with the secondary blue used for bars and fills

The specific hex: `#F5A623`. Not Power BI's default gold — a slightly desaturated warm amber that sits better next to the dark grey.

## Why dual-currency (INR + USD)

Four KPI cards instead of two. Could have shown only USD with a toggle for INR. Instead, both are shown simultaneously.

The reason: the two audiences read different numbers. The branch manager cares about INR (that's what the P&L is in). The regional director cares about USD (that's what rolls up to HQ). Making the toggle explicit means the conversation doesn't stall on "wait, which currency am I looking at?"

The cost of showing both: ~20% more screen real estate at the top of the dashboard. Worth it.

## Why Commercial vs Non-Commercial as the primary split

Freight forwarding revenue fundamentally has two sources:
- **Commercial** — sales-team-driven volume, where the branch actively hunts
- **Non-Commercial** — inherited / referred / route accounts, where the branch services but doesn't actively sell

They have totally different margins, different growth profiles, and different leadership expectations. Treating them as a single revenue pool hides the real story, which is *"is our Commercial book growing?"* — the answer to which determines whether the sales team is earning its keep.

The dashboard makes this split unavoidable. You can't look at the top-line revenue without also seeing the Commercial/Non-Commercial mix.

## Why bar charts AND donuts for the same data

Looks redundant. Is deliberate.

- **Bars** answer "how big is each category?" precisely — you can read the numbers off the chart.
- **Donuts** answer "what's the proportion?" at a glance — you don't need the numbers, you see the ratio.

Different mental modes for different questions. A quarterly review focuses on the ratios (donut). A weekly ops review focuses on the absolute numbers (bars).

## Why the pipeline table has 8 columns (not 4)

The temptation with pipeline tables is to minimize them — "just show customer, value, stage." That works for individual contributors but fails for managers because the manager's question is rarely about a single opportunity; it's about patterns across the pipeline.

Eight columns (Customer · Sales Person · Lanes · Potential Conversion · Remarks · Revenue Potential · Vertical · Volume) lets the manager sort and filter to find:

- All opportunities from a single rep (spot over/under-pipelined reps)
- All opportunities in a single vertical (prep for a vertical strategy conversation)
- All "Quoted" opportunities (follow-up queue)
- All high-value lanes (concentration analysis)

The table is the "diagnostic tool" — the charts summarize, the table enables drill-down.

## Why the Conversion column has 5 states, not 3

The obvious three-state taxonomy — "Lost / Open / Won" — was rejected because "Open" hides all the signal. In practice, the meaningful states are:

- **Converted** → already a customer, shipping
- **Nominated** → customer has named us as preferred provider; conversion is a formality
- **Quoted** → quote is out, waiting on customer decision
- **1 month** → expected conversion ~30 days
- **Next week** → expected conversion ~7 days

The last three are all technically "Open" but mean very different things. Collapsing them loses the management signal about where the pipeline actually sits.

## Why slicers at the top (not side)

Power BI defaults favor a left-rail navigation. Both dashboards here have top-mounted slicers because:

- The top strip matches how the original Excel sheet worked — users were already trained on that layout
- Horizontal slicers take less screen space than vertical ones for the same set of filters
- Eye path is top-to-bottom; filters first, then the data responds below

The cost: fewer slicer options fit horizontally. Resolved by keeping the filter count tight (never more than 4 slicers) and using compact "All" dropdowns rather than scrolling lists.

## Things I would change given more time

- **Year-over-year comparisons** — currently absent because the deployed dataset didn't have enough history. A `YoY Revenue %` tile would be the single most valuable addition for month-12+.
- **Drill-through page** — currently the employee table is static. A drill-through to a per-employee detail page (their customers, their lanes, their GP margin trend) would add meaningful depth without cluttering the main canvas.
- **Alert rules** — a "lane concentration > 35%" automated alert would catch the exposure issue without needing a human to notice the bar chart.
- **Mobile layout** — the current layouts are desktop-first. A phone layout for quick-check on the go is an obvious v2.
