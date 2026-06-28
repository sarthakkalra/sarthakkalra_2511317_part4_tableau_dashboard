# Part 3 — Executive Dashboard Design

One single-page executive dashboard, designed for a CEO / Sales Director / Operations Head to scan in under 30 seconds and then drill into.

## Design intent

- **F-pattern reading flow:** headline KPIs across the top, the two "what & where" charts in the middle, diagnostic detail along the bottom.
- **Top-down hierarchy:** *What happened* (KPIs) → *Where/When* (trend + map) → *Why* (category, discount, shipping, returns).
- **One global filter strip** (Region, Category, Segment, Date) so every view stays in sync.
- **Fixed size** 1300 × 900 px ("Generic Desktop") for predictable rendering on screens and in screenshots.

---

## Wireframe (Markdown)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  EXECUTIVE SALES & PROFITABILITY DASHBOARD            FY2024–FY2025  (₹)        │
│  Filters:  [ Region ▾ ] [ Category ▾ ] [ Segment ▾ ] [ Order Date ▭▭ ]         │
├──────────────┬──────────────┬──────────────┬──────────────┬────────────────────┤
│  TOTAL SALES │ TOTAL PROFIT │ PROFIT MARGIN│ TOTAL ORDERS │   RETURN RATE       │   ← KPI ROW
│  ₹217.0 M    │  ₹33.3 M     │   15.35%     │   4,200      │     4.55%           │
│  ▲ vs 2024   │  ▲ vs 2024   │   ▼ −0.3 pp  │   AOV ₹51.7k │   191 returns       │
├──────────────┴──────────────┴──────┬───────┴──────────────┴────────────────────┤
│   SALES & PROFIT TREND (monthly)    │      REGIONAL PERFORMANCE (map + bars)     │   ← MIDDLE ROW
│   dual-axis line, 24 months         │      India state map, sized by sales,      │
│   sales line + profit line          │      coloured by margin %                  │
│                                     │                                            │
├───────────────┬─────────────────────┴──────────────┬─────────────────────────────┤
│ CATEGORY       │   DISCOUNT vs PROFIT               │   SHIPPING PERFORMANCE       │   ← BOTTOM ROW
│ PROFITABILITY  │   (bar: avg profit by discount     │   (bar: avg delivery days     │
│ (bar by        │    bucket, coloured by margin)     │    by ship mode)              │
│  category +    │                                    │                              │
│  sub-category) ├────────────────────────────────────┼─────────────────────────────┤
│                │   CUSTOMER SEGMENT ANALYSIS        │   RETURN ANALYSIS            │
│                │   (sales & margin by segment)      │   (return rate by category)  │
└───────────────┴────────────────────────────────────┴─────────────────────────────┘
                          [ Source: dashboard_sales_data.xlsx · 4,200 orders ]
```

---

## Layout specification

| Zone | Height | Contents | Purpose |
|---|---|---|---|
| **Title bar** | ~8% | Dashboard title, currency note, global filter strip | Orientation + control |
| **KPI row** | ~18% | 5 KPI cards: Total Sales, Total Profit, Profit Margin, Total Orders, Return Rate | Instant health check |
| **Middle row** | ~37% | Sales Trend (left ~55%) · Regional Performance map (right ~45%) | When & Where |
| **Bottom row** | ~37% | Category Profitability · Discount vs Profit · Shipping Performance · Customer Segment · Return Analysis | Why (diagnostics) |

### KPI card design
Each card = large bold value + small label + a tiny secondary line (YoY arrow or sub-metric). Consistent card size, generous padding, thin divider lines only.

### Global filters (apply to all sheets)
- **Region** (dropdown, single/multi)
- **Category** (dropdown)
- **Customer Segment** (dropdown)
- **Order Date** (range slider)

### Dashboard actions
- **Map click → filter** all other sheets to the selected state/region.
- **Category bar click → filter** sub-category, discount and return views.
- **Hover tooltips** everywhere with sales, profit, margin and order count.
- **Highlight** on shared dimensions (e.g. hovering a segment highlights it across views).

---

## Colour system (used consistently across all sheets)

| Element | Colour | Hex |
|---|---|---|
| Sales / primary | Deep blue | `#1F4E79` |
| Profit (positive) | Teal-green | `#2E8B57` |
| Loss / negative / risk | Muted red | `#C0392B` |
| Neutral accent / discount | Amber | `#E1A700` |
| Background | Off-white | `#F7F7F5` |
| Text / gridlines | Charcoal / light grey | `#2B2B2B` / `#D9D9D9` |

Diverging margin map: red (low/negative margin) → grey → green (high margin), zero-centred so loss areas are unmistakable.

This single page satisfies the brief: 5 KPI cards on top, trend + regional in the middle, and category, discount, shipping, segment and return diagnostics on the bottom — all filterable and colour-consistent.
