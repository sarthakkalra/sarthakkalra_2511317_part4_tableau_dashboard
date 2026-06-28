# Chart Selection Justification

**Project:** Executive Sales & Profitability Dashboard
**Dataset:** `dashboard_sales_data.xlsx` (4,200 orders, FY2024–FY2025)

This document justifies every chart on the dashboard: the question it answers, why the chosen visual is the best fit, why the obvious alternatives are worse, the visual encodings used, and the design principles and pitfalls considered.

---

## 1. Sales & Profit Trend — Dual-Axis Line Chart

**Question answered:** How are sales and profit moving month-over-month across the 24-month period, and is there seasonality or a year-over-year shift?

**Why this chart is best:** A line chart is the canonical way to show a continuous quantity over continuous time. Plotting sales and profit as two synchronized lines lets the eye track both level and the *gap* (margin) simultaneously across all 24 months.

**Why alternatives are worse:**
- *Bar chart per month* — 24 bars × 2 measures becomes cluttered and hides the slope/trend that lines convey instantly.
- *Area chart* — stacking would imply sales and profit add up, which is false (profit is a subset of sales).
- *Single combined number/KPI* — loses all seasonality (e.g. the Aug-2024 dip to ₹6.3M and the Jul/Aug-2025 peaks ~₹10.7–10.9M).

**Encoding:** Position (x = month, y = ₹). **Colour:** sales = deep blue `#1F4E79`, profit = teal-green `#2E8B57`. **Size:** uniform 2px lines with point markers. **Tooltip:** month, sales, profit, margin %, orders. **Filters:** Region, Category, Segment, Date.

**Design principles:** continuous date axis, zero-based y, light gridlines, two-colour limit. **Mistakes avoided:** no dual axis with mismatched/​misleading scales (axes are clearly labelled and not truncated to exaggerate), no spaghetti of too many lines.

---

## 2. Regional Performance — Filled Map (Sales size + Margin colour)

**Question answered:** Which regions/states generate the most revenue, and is that revenue high- or low-quality (margin)?

**Why this chart is best:** Geography is inherently spatial; a map leverages people's instant geographic recognition. Encoding **two** variables — size/intensity for sales and a diverging colour for margin — answers "big *and* profitable?" in one glance.

**Why alternatives are worse:**
- *Table of states* — accurate but slow to read; spatial clustering (e.g. all four regions) is lost.
- *Single bar chart of sales* — shows volume but not the margin-quality dimension and ignores geography.
- *Pie of regional share* — only 4 regions that are nearly equal (South 30% → East 22%); a pie makes near-equal slices hard to compare.

**Encoding:** Position (lat/long). **Colour:** diverging red→grey→green on margin %, centred at 15.35%. **Size:** `SUM(Sales)`. **Tooltip:** state, region, sales, profit, margin, orders, return rate. **Filters:** Category, Segment, Date.

**Design principles:** diverging palette anchored at the overall mean so under-performers read red; colour-blind-safe red/green substituted with a teal/orange ramp where needed. **Mistakes avoided:** not using rainbow colour, not sizing by profit (which would hide loss areas).

---

## 3. Category Profitability — Horizontal Bar (Profit, coloured by Margin)

**Question answered:** Which categories and sub-categories make money, and which destroy it?

**Why this chart is best:** Bars are the most accurate encoding for comparing magnitudes across a modest set of categories. Horizontal orientation gives long sub-category labels room to breathe. Colouring by margin adds a second, diagnostic dimension on top of absolute profit.

**Why alternatives are worse:**
- *Pie/donut* — cannot show negative values (Furniture sub-categories run thin/near-loss) and makes ranking imprecise.
- *Treemap* — good for share but poor for precise profit comparison and can't show negatives clearly.
- *Bubble chart* — less precise than bars for a simple "rank by profit" question.

**Encoding:** Position/length = profit. **Colour:** diverging by margin (Technology green ~18%, Furniture red ~7%). **Tooltip:** category, sub-category, sales, profit, margin. **Filters:** Region, Segment, Date. **Sort:** descending profit.

**Design principles:** sorted bars, zero reference line, length-based comparison. **Mistakes avoided:** no 3D bars, no truncated axis, no colour used decoratively.

---

## 4. Customer Segment Analysis — Bar (Sales) + Margin/Return overlay

**Question answered:** How do Consumer, Corporate and Home Office compare on revenue, margin and returns?

**Why this chart is best:** Only three categories → simple sorted bars are the clearest, most honest comparison; an overlaid margin/return encoding adds the quality lens without a second chart.

**Why alternatives are worse:**
- *Pie* — three near-equal slices (₹70.6M–₹74.5M) are visually indistinguishable.
- *Packed bubbles* — imprecise for values this close together.
- *Line* — segments aren't ordered/continuous, so a line implies a false sequence.

**Encoding:** Length = sales; colour = margin; label/tooltip = return rate. **Tooltip:** segment, sales, profit, margin, orders, return rate. **Filters:** Region, Category, Date.

**Design principles:** consistent bar widths, single hue family. **Mistakes avoided:** not exaggerating tiny differences with a non-zero baseline.

---

## 5. Shipping Performance — Bar (Avg Delivery Days by Ship Mode)

**Question answered:** How fast is each shipping mode, and does speed relate to satisfaction/returns?

**Why this chart is best:** Four discrete modes compared on a single average → a sorted bar chart is the precise, uncluttered choice. A secondary rating/return marker links speed to outcome.

**Why alternatives are worse:**
- *Line* — ship modes are categorical, not a time series.
- *Pie* — shows composition (count share) but not the average-days metric we care about.
- *Box plot* — informative but harder for an executive audience to read at a glance.

**Encoding:** Length = avg delivery days; sequential blue (faster = lighter). **Tooltip:** ship mode, avg days, orders, avg rating, return rate. **Sort:** ascending days (Same Day 0.4 → Standard 4.7). **Filters:** Region, Category, Date.

**Design principles:** sequential (not categorical) colour for an ordered quantity, one decimal precision. **Mistakes avoided:** no dual-axis confusion between days and rating scales.

---

## 6. Discount vs Profit — Bar by Discount Bucket (with optional scatter + trend)

**Question answered:** How does the level of discounting affect profitability?

**Why this chart is best:** Bucketed bars show the **monotonic decline** in average profit/margin as discount rises (20.6% → −5.0%) far more legibly than 4,200 raw points. An optional scatter of discount vs profit with a downward trend line provides the granular proof behind the buckets.

**Why alternatives are worse:**
- *Single scatter only* — 4,200 points overplot; the headline relationship is harder to read than bucketed bars.
- *Line chart* — discount buckets are ordinal categories; bars are more honest than implying a continuous interpolation.
- *KPI number* — collapses the whole relationship into one figure and hides the cliff at 30%+.

**Encoding:** Length = avg profit/margin; colour green→red by margin so the loss band is unmistakable. **Tooltip:** bucket, orders, avg profit, margin, loss-order %. **Filters:** Region, Category, Segment.

**Design principles:** ordered buckets, zero reference line, colour reinforces the loss threshold. **Mistakes avoided:** not cherry-picking bins; bucket edges chosen on round, defensible boundaries.

---

## 7. Return Analysis — Bar (Return Rate by Category) with mean reference line

**Question answered:** Where do returns concentrate and how much revenue is at risk?

**Why this chart is best:** A sorted bar of return rate by category, with a reference line at the overall 4.55%, immediately shows which categories are above the norm (Furniture 7.7%) and which are below (Technology 3.0%).

**Why alternatives are worse:**
- *Pie of return counts* — conflates volume with rate and hides the per-category propensity.
- *Gauge* — pretty but low-information and imprecise.
- *Heat map* — overkill for a single rate across three categories.

**Encoding:** Length = return rate; sequential red (darker = higher); reference line at mean. **Tooltip:** category, returns, orders, rate, sales at risk. **Filters:** Region, Segment, Date.

**Design principles:** benchmark reference line for context, sequential colour for an ordered quantity. **Mistakes avoided:** not presenting raw counts without a denominator (which would mislead, since categories have different order volumes).

---

## Cross-cutting design principles applied to all charts

| Principle | How it's applied |
|---|---|
| **One question per chart** | Each view answers a single, stated question |
| **Right encoding for the task** | Position/length for precise comparison; colour for a secondary quality metric |
| **Honest scales** | Zero-based axes; no truncation to exaggerate differences |
| **Consistent palette** | Blue = sales, green = profit/good, red = loss/risk, amber = discount throughout |
| **Benchmark context** | Reference lines (overall margin, mean return rate) anchor "good vs bad" |
| **Minimal ink** | No 3D, no heavy gridlines, no decorative colour |
| **Accessible colour** | Diverging/sequential ramps chosen to remain distinguishable for colour-vision deficiency |

## Common mistakes deliberately avoided

- Pie charts for >5 near-equal categories.
- Dual axes with hidden or mismatched scales.
- Truncated y-axes that exaggerate small differences.
- Rainbow colour for ordered quantities.
- Showing counts without denominators (rates).
- Overplotted raw scatter where a binned summary communicates better.
