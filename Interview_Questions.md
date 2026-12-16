# Superstore Tableau Project — Data Visualization & Analytics Interview Guide

## 1. How did you structure your analytical story for the Superstore dataset?
I followed a three-part business narrative rather than displaying disconnected charts:
1. **Executive Baseline (`Sheet 1 A–D` & `Sheet 2`):** Established headline scale (`$2,327K` in sales, `$292K` in profit, `12.56%` profit margin, and `5,111` orders) alongside monthly revenue and profit trends to show overall growth and seasonal peaks.
2. **Root-Cause Diagnosis (`Sheet 3` & `Sheet 4`):** Pinpointed where margin leaks—specifically loss-making sub-categories (such as `Tables`, `Bookcases`, and `Supplies`) and aggressive discount tiers above `20%` that turn positive revenue into net losses.
3. **Regional Prioritization & Action (`Sheet 5` & `Story 1`):** Compared regional and segment efficiency (highlighting opportunities in the `Central` region's `Consumer` segment) and translated findings into concrete guardrails like capping standard discounts at `20%`.

---

## 2. Why did you choose specific chart types for each question?
* **KPI Cards (`Sheet 1 A–D`):** Give executives immediate top-line context before diving into breakdowns.
* **Continuous Line Chart (`Sheet 2`):** Best for tracking time-series continuity, seasonality, and divergences between sales volume and profit across months.
* **Sorted Bar / Column Chart (`Sheet 3`):** Makes ranking sub-categories and spotting negative profit contributors effortless compared to unsorted tables.
* **Discount-Tier Breakdown (`Sheet 4`):** Groups continuous discount rates into clear business thresholds so stakeholders can see the exact point where profit margin erodes.
* **Region × Segment Matrix / Efficiency View (`Sheet 5`):** Allows two-dimensional comparison across geographic regions and customer segments without crowding a single axis.
* **Tableau Story (`Story 1`):** Guides non-technical readers step-by-step from high-level summary to root cause and recommended actions.

---

## 3. Why is Profit Margin (`SUM(Profit) / SUM(Sales)`) better than averaging row-level profit ratios?
In Tableau, averaging a row-level profit ratio (`AVG([Profit]/[Sales])`) weights small or outlier orders equally with large orders, distorting true financial performance. Computing an **aggregate ratio** (`SUM([Profit]) / SUM([Sales])`, which equals `12.56%` overall) weights performance by actual dollar volume—giving an accurate picture of how much profit is retained per dollar of sales.

---

## 4. What is the difference between Discrete (blue) and Continuous (green) date pills in Tableau, and why does it matter?
* **Discrete pills (blue)** create distinct headers or labels (for example, grouping every January across multiple years into a single `January` bucket).
* **Continuous pills (green)** create a flowing axis along a timeline (for example, plotting each month chronologically across years).
Using a **continuous** month axis preserves true chronological order and reveals multi-year trends and seasonal patterns accurately.

---

## 5. What key business finding stood out most in your Superstore analysis?
Revenue growth alone does not guarantee profitability when heavy discounting is used to drive volume. High discount tiers—especially above **20%**—severely compress or invert profit margins, and certain product sub-categories (`Tables`, `Bookcases`, and `Supplies`) can weigh down overall profitability even when headline sales look strong.

---

## 6. What actionable recommendations would you present to leadership?
1. **Enforce Discount Guardrails Above 20%:** Require approval or set automated limits on discounts exceeding `20%`, where margin erosion becomes severe.
2. **Audit Loss-Making Sub-Categories:** Review pricing, shipping costs, and promotional rules on `Tables`, `Bookcases`, and `Supplies` rather than pushing volume indiscriminately.
3. **Improve Regional & Segment Execution:** Replicate stronger discounting discipline and fulfillment efficiency in underperforming slices such as the `Central` region's `Consumer` segment.

---

## 7. How did you design your dashboard and story for usability and executive clarity?
* **Clean Visual Hierarchy:** Placed KPI cards at the top, analytical charts below, and concise takeaways/action items where decision-makers can act on them.
* **Interactivity:** Enabled cross-filtering (such as filtering by sub-category) so users can drill down without cluttering the canvas with redundant charts.
* **Reduced Clutter:** Removed unnecessary chart junk, set views to fit cleanly within their containers, and used clear captions in the 3-slide story so each slide communicates one main point.
