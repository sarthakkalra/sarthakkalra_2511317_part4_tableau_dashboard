# Business Insights

**Project:** Executive Sales & Profitability Dashboard
**Dataset:** `dashboard_sales_data.xlsx` — 4,200 orders, FY2024–FY2025, ₹217.0M total sales, ₹33.3M total profit (15.35% blended margin).

Every number below is computed directly from the dataset. Each insight follows: **Observation → Evidence → Business Interpretation → Recommended Action.**

---

## Insight 1 — Furniture is the margin sink-hole (Category)

- **Observation:** Furniture sells well but barely makes money.
- **Evidence:** Furniture generated ₹51.64M in sales (24% of revenue) but only ₹3.56M profit — a **6.89% margin** versus Technology's 18.22% and Office Supplies' 14.85%. Its worst sub-categories: Tables (5.67%), Bookcases (5.71%), Furnishings (7.86%), Chairs (8.25%).
- **Interpretation:** Roughly a quarter of revenue is being processed at near-breakeven, dragging the blended margin down. Furniture also has the highest average discount (16.2% vs 12.3% Technology).
- **Recommended action:** Re-price or cap discounts on Tables and Bookcases, renegotiate supplier costs, and rationalise the lowest-margin SKUs. A 3-point margin gain on Furniture alone would add ≈₹1.5M profit.

---

## Insight 2 — Technology carries the business (Category / Sub-category)

- **Observation:** Technology is the profit engine.
- **Evidence:** Technology delivered ₹28.04M profit — **84% of total company profit** — on ₹153.9M sales at an 18.22% margin. Phones (18.49%), Accessories (18.33%), Machines (18.07%) and Copiers (18.00%) are the top-margin sub-categories.
- **Interpretation:** The company is highly dependent on one category; this is both a strength and a concentration risk.
- **Recommended action:** Protect and grow Technology share of mix (bundle, cross-sell, ensure stock availability), while diversifying profit sources so the business isn't single-category dependent.

---

## Insight 3 — Discounts above 20% destroy profit (Discount Impact)

- **Observation:** There is a clear profitability cliff as discounting rises.
- **Evidence:** Average margin by discount band: **0% → 20.56%**, 1–10% → 17.01%, 11–20% → 13.63%, 21–30% → **8.05%**, **31%+ → −4.95%**. In the 21–30% band 19% of orders lose money; in the 31%+ band **72%** do. Loss-making orders carry an average discount of 27.3% vs 12.7% on profitable orders.
- **Interpretation:** Discounting beyond ~20% is, on average, value-destroying — the extra volume does not compensate for the margin given away.
- **Recommended action:** Set a default discount ceiling at 20%; require senior approval above it. Audit the 64 orders in the 31%+ band, which collectively lost ₹0.10M.

---

## Insight 4 — Loss-making orders are concentrated and fixable (Business Risk)

- **Observation:** Losses come from a small, identifiable pocket.
- **Evidence:** 288 orders (6.9%) are loss-making. **269 of them (93%) are Furniture**, only 5 are Technology. The single worst order lost ₹17,758.
- **Interpretation:** Value destruction is not random — it sits at the intersection of Furniture + high discount. This is a tightly scoped, addressable problem rather than a systemic one.
- **Recommended action:** Apply a "Loss Making Order" guardrail in the order system that flags any Furniture order with >20% discount before approval.

---

## Insight 5 — Regions are balanced, but margin quality varies (Regional Performance)

- **Observation:** Revenue is spread fairly evenly, yet margin leadership differs from volume leadership.
- **Evidence:** South leads on sales (₹64.69M, 15.44% margin) and North follows (₹54.56M). But **East has the highest margin at 15.55%** despite the lowest sales (₹48.86M); West has the lowest margin (15.14%). Rajasthan is the single largest state (₹20.84M sales).
- **Interpretation:** There's no single weak region, but the West converts revenue to profit least efficiently and the East does it best.
- **Recommended action:** Study East's product/discount mix and replicate it in the West. Treat Rajasthan as a flagship market for pilots.

---

## Insight 6 — Faster shipping correlates with fewer returns (Shipping Performance)

- **Observation:** Speed and quality move together.
- **Evidence:** Same Day ships in **0.4 days** with a **2% return rate**; First/Second/Standard Class run 1.8–4.7 days at a **5% return rate**. Standard Class (the slowest, 4.7 days) is also the dominant mode (2,435 orders, 58%).
- **Interpretation:** The mode most customers receive is the slowest, and slower shipping aligns with higher returns. Faster modes protect satisfaction.
- **Recommended action:** Pilot upgrading high-value or return-prone orders to faster modes and measure the return-rate reduction; the return saving may offset the shipping cost.

---

## Insight 7 — Returns hurt satisfaction and put revenue at risk (Returns)

- **Observation:** Returns are modest overall but quality-linked and category-concentrated.
- **Evidence:** Overall return rate is **4.55%** (191 orders). Furniture returns at **7.7%** vs Technology 3.0% and Office Supplies 3.7%. Returned orders score an average customer rating of **3.66** vs **4.08** for non-returned, and represent **₹8.76M of sales** and ₹1.07M of profit at risk.
- **Interpretation:** Furniture is both the least profitable *and* the most returned category — a compounding problem. Returns clearly depress ratings.
- **Recommended action:** Root-cause Furniture returns (sizing, damage-in-transit, expectations) and tighten packaging/QA; even halving Furniture's return rate meaningfully protects revenue and ratings.

---

## Insight 8 — Customer segments are near-identical; differentiation is thin (Customer Segment)

- **Observation:** The three segments perform almost the same.
- **Evidence:** Home Office ₹74.50M (15.51% margin, 6% returns), Consumer ₹71.89M (15.34%, 4%), Corporate ₹70.63M (15.18%, 4%). Sales differ by under 6% across segments; Home Office has the **highest return rate (6%)**.
- **Interpretation:** There is little segment-level specialisation — the business treats all customers similarly. Home Office's higher returns are the one differentiator worth probing.
- **Recommended action:** Develop segment-specific offers (e.g. bulk/contract pricing for Corporate) to lift the highest-potential segment, and investigate why Home Office returns more.

---

## Insight 9 — Growth is flat and margin is slipping (Sales Trend / Business Risk)

- **Observation:** Year-over-year growth is weak and slightly margin-dilutive.
- **Evidence:** Sales grew from ₹106.24M (2024) to ₹110.78M (2025) — **+4.3%** — while profit grew only **+2.2%** (₹16.47M → ₹16.83M). Blended margin slipped from **15.51% to 15.20%**. Monthly sales are seasonal, dipping to ₹6.3M (Aug-2024) and peaking ~₹10.9M (Aug-2025).
- **Interpretation:** The business is growing top-line but converting it to profit slightly less efficiently each year — a quiet margin-erosion trend likely driven by discounting and Furniture mix.
- **Recommended action:** Set a margin-defence target for 2026 (e.g. recover to 15.5%+) by acting on Insights 1 and 3, and plan inventory/marketing around the recurring Q3 (Jul–Sep) demand peak.

---

## Insight 10 — Marketing channels are efficient but Organic dominates (Business Opportunity)

- **Observation:** Acquisition is heavily organic, with paid channels delivering similar margins.
- **Evidence:** Organic drove ₹88.78M sales (41% of revenue, 15.1% margin); Paid ₹40.11M (15.1%), Email ₹34.51M (15.5%), Social ₹31.10M (15.8%), Referral ₹21.21M (15.7%). Margins are remarkably consistent (15.1–15.8%) across channels.
- **Interpretation:** The business leans on free/organic demand; paid channels are not margin-dilutive, so there is headroom to scale them. Referral is small but high-margin.
- **Recommended action:** Test scaling Social and Referral (highest-margin channels) and formalise a referral programme to grow profitable, low-cost acquisition. Treat the 24 unknown-channel orders as a tracking gap to fix.

---

## Insight summary table

| # | Theme | Headline metric | Direction |
|---|---|---|---|
| 1 | Furniture margin | 6.89% vs 18.22% Tech | ⚠ Risk |
| 2 | Technology profit | 84% of total profit | ★ Strength / concentration |
| 3 | Discount cliff | 20.6% → −5.0% margin | ⚠ Lever |
| 4 | Loss orders | 269/288 are Furniture | ⚠ Fixable |
| 5 | Regional quality | East 15.55% best margin | ◐ Mixed |
| 6 | Shipping & returns | Same Day 2% vs others 5% | ★ Opportunity |
| 7 | Returns | Furniture 7.7%, rating 3.66 vs 4.08 | ⚠ Risk |
| 8 | Segments | <6% spread, Home Office 6% returns | ◐ Thin |
| 9 | Growth/margin | +4.3% sales, margin 15.51→15.20% | ⚠ Erosion |
| 10 | Channels | Organic 41%, Social/Referral best margin | ★ Opportunity |
