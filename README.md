# Executive Sales & Profitability Dashboard — Tableau

A Fortune-500-style executive dashboard and data-storytelling project built on a 24-month retail orders dataset (FY2024–FY2025). It turns 4,200 orders into a single, decision-ready view for senior leadership, supported by full analysis, build documentation, insights and a narrative story.

---

## Project Title
**Executive Sales & Profitability Dashboard — Retail Performance (FY2024–FY2025)**

## Business Problem
Leadership lacks a single, trustworthy view of how the retail business is performing and *why*. Sales are healthy, but profit quality, discounting discipline, shipping speed and returns are not visible in one place — so margin leakage goes unnoticed. This project delivers one executive dashboard that answers: **How are we doing, where, and what is quietly hurting profit?**

## Objectives
- Provide an at-a-glance health check via executive KPIs.
- Reveal sales and profit trends, regional and category performance.
- Expose the profit impact of discounting, shipping and returns.
- Translate the data into clear, prioritised business actions.
- Document everything so the dashboard is fully reproducible in Tableau.

## Dataset Description
`data/dashboard_sales_data.xlsx` — **4,200 rows × 20 columns**, one row per order, FY2024–FY2025, currency INR (₹). A second sheet, `data_dictionary`, documents every field.

| Group | Fields |
|---|---|
| IDs | `order_id`, `customer_id` |
| Dates | `order_date`, `ship_date` |
| Customer / Geo | `customer_segment`, `region`, `state`, `city` |
| Product | `category`, `sub_category`, `product_name` |
| Order facts | `ship_mode`, `sales`, `quantity`, `discount`, `profit`, `return_flag`, `delivery_days`, `customer_rating`, `campaign_channel` |

Data quality: 0 duplicate rows, 0 duplicate order IDs, only 56 missing cells (customer_rating ×32, campaign_channel ×24). Full EDA in `outputs/data_analysis.md`.

## Folder Structure
```
part4_tableau_dashboard/
├── data/
│   └── dashboard_sales_data.xlsx
├── tableau/
│   ├── executive_dashboard.twbx          (export from Tableau — see HOW_TO_BUILD_TWBX.md)
│   └── HOW_TO_BUILD_TWBX.md
├── outputs/
│   ├── data_analysis.md                  (Part 1 — EDA)
│   ├── calculated_fields.md              (Part 2 — Tableau formulas)
│   ├── dashboard_design.md               (Part 3 — wireframe & layout)
│   ├── tableau_sheets_spec.md            (Part 4 — sheet specs)
│   ├── chart_selection_justification.md  (Part 5)
│   ├── business_insights.md              (Part 6)
│   ├── dashboard_story.md                (Part 7)
│   ├── tableau_build_guide.md            (Part 10 — step-by-step)
│   ├── kpi_design.md                     (Part 11)
│   └── design_principles_and_screenshot_checklist.md  (Parts 12 & 13)
├── screenshots/
│   ├── README.md
│   ├── full_dashboard.png
│   ├── sales_trend_view.png
│   ├── regional_performance_view.png
│   ├── category_profitability_view.png
│   └── filter_interaction_view.png
└── README.md
```

## Tableau Workbook
`tableau/executive_dashboard.twbx` — a packaged workbook (data embedded) containing the five KPI cards, seven analysis sheets and the assembled executive dashboard. Build it by following `outputs/tableau_build_guide.md`, then **File → Export Packaged Workbook**. See `tableau/HOW_TO_BUILD_TWBX.md`.

## Calculated Fields
13 fields (full formulas in `outputs/calculated_fields.md`):
Profit Margin, Cost, Average Order Value, Return Rate, Shipping Delay Bucket, Discount Bucket, High Value Order, Loss Making Order, Profit Category, Delivery Status, Customer Lifetime Sales (LOD), Sales Band, Order Year/Month.

## Dashboard Components
- **KPI band** (top): Total Sales, Total Profit, Profit Margin, Total Orders, Return Rate.
- **Middle row:** Sales & Profit Trend (dual-axis line) · Regional Performance (map).
- **Bottom row:** Category Profitability · Discount vs Profit · Shipping Performance · Customer Segment · Return Analysis.

## KPIs (actual values)
| KPI | Value |
|---|---|
| Total Sales | ₹217.0M |
| Total Profit | ₹33.3M |
| Profit Margin | 15.35% |
| Average Order Value | ₹51,671 |
| Total Orders | 4,200 |
| Return Rate | 4.55% |
| Avg Delivery Days | 3.59 |
| Customer Count | 4,096 |

Details and conditional-formatting rules in `outputs/kpi_design.md`.

## Filters
Region · Category · Customer Segment · Order Date — all applied to every sheet on the dashboard.

## Dashboard Actions
- **Map click** → filters all views to the selected state/region.
- **Category bar click** → filters discount, return and shipping views.
- **Segment hover** → highlights the segment across sheets.
- Rich tooltips (sales, profit, margin, orders) on every mark.

## Business Insights Summary
Ten data-backed insights in `outputs/business_insights.md`. Headlines:
- **Technology = 84% of profit** (18.2% margin); **Furniture barely profitable** (6.9%).
- **Discounts >20% destroy margin** (20.6% → −5.0%); **93% of loss-making orders are Furniture**.
- **Same-Day shipping** has the lowest return rate (2% vs 5%); **Furniture returns at 7.7%**.
- **YoY sales +4.3% but margin slipped** 15.51% → 15.20%.

## Dashboard Story Summary
A healthy, well-diversified business is quietly leaking margin through one weak category (Furniture) and a thin band of deep discounts — both concentrated, measurable and fixable. Full narrative for CEO / Sales Director / Operations Head in `outputs/dashboard_story.md`.

## Assumptions
Currency = INR; order grain = `order_id`; `discount` is a fraction; `profit` is net (so `Cost = Sales − Profit`); `delivery_days` = order→ship lead time; `return_flag` is order-level. (Full list in `outputs/data_analysis.md`.)

## Limitations
Two-year snapshot; no itemised cost breakdown; `delivery_days` is ship lead time not last-mile; minor missingness (<1%); dataset appears synthetic — validate exact figures against finance systems before acting.

## Repository Structure
See **Folder Structure** above and **Part 9** in the assignment for the canonical tree.

## Screenshots
Five required captures in `screenshots/` (full dashboard, sales trend, regional, category, filter interaction). See `screenshots/README.md` and the Part 13 checklist.

## How to Open
1. Install **Tableau Desktop** or use free **Tableau Public**.
2. Open `tableau/executive_dashboard.twbx` (data is embedded — no extra setup).
   *To rebuild from scratch:* connect to `data/dashboard_sales_data.xlsx` and follow `outputs/tableau_build_guide.md`.
3. Read `outputs/dashboard_story.md` for the narrative and `outputs/business_insights.md` for the findings.

## Future Improvements
Customer lifetime-value & cohort retention; price-elasticity modelling per category; return root-cause analysis; a margin-bridge to decompose the YoY slip; and channel ROI once marketing spend is available.
