# datax-data-analyst-internship-task2
# Superstore Sales & Profitability Analysis (Tableau)

**Live Interactive Dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/nareshwar.perer.s)

![Superstore Executive Dashboard](Superstore_Executive_Dashboard.png)

## Executive KPI Summary

| Metric | Value | Takeaway |
| :--- | :--- | :--- |
| **Total Sales** | $2,327K | Strong top-line revenue with recurring Q4 peaks |
| **Total Profit** | $292K | Healthy overall dollars, but eroded by heavy discounting |
| **Profit Margin** | 12.56% | Pulled down by loss-making products and high-discount tiers |
| **Total Orders** | 5,111 | Broad order volume across segments and regions |

## Key Findings & Recommendations

1. **Cap Discounts at 20%:** Profit margins deteriorate sharply once discounts exceed 20%, flipping orders into net losses. Enforce discount approval thresholds above 20%.
2. **Fix Loss-Making Sub-Categories:** Sub-categories such as **Tables**, **Bookcases**, and **Supplies** drag down profitability. Audit unit pricing, shipping costs, and promotional rules on these lines.
3. **Lift Central Region Margin:** Address margin leakage in the **Central** region (especially the **Consumer** segment) by tightening discounting and reviewing fulfillment costs.

## Chart Selection & Storytelling Structure

* **KPI Cards (`Sheet 1 A–D`):** Fast executive baseline for sales, profit, margin, and order volume.
* **Monthly Trend (`Sheet 2`):** Continuous time-series line to spot seasonality and revenue-vs.-profit divergence.
* **Sub-Category Ranking (`Sheet 3`):** Sorted horizontal bars to immediately separate top profit drivers from net losers.
* **Discount Impact (`Sheet 4`):** Tiered comparison showing how discount levels impact profit ratio.
* **Regional Efficiency (`Sheet 5`):** Cross-tab/matrix view comparing performance across regions and customer segments.
* **3-Slide Story (`Story 1`):** Guided narrative moving from **Overview** to **Profit Leakage** to **Action Plan**.
