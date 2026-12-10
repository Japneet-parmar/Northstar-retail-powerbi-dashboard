# Northstar Retail — Power BI Performance Dashboard

A three-page Power BI dashboard that tells a retail company's leaders whether they are on target, where the problems are, and what fixing them is worth. It covers three years of orders (January 2023 to December 2025) across four product categories, three sales channels and six provinces.

**Tools:** Power BI Desktop, DAX
**Skills:** KPI design, dashboard design, what-if analysis, data validation, executive reporting, critical review of AI output

> Group project completed for the Business Insights & Analytics program at Humber Polytechnic. This dashboard builds on the cleaned data from my [SQL data cleaning project](https://github.com/Japneet-parmar/retail-sales-data-cleaning-sql): all KPI totals were reconciled to the SQL results.
>
> **My role:** I designed the dashboard structure: page names and titles, the user-and-decision line under each title, the four-message executive summary, page navigation buttons, and a consistent header, colours and layout across pages.

---

## Page 1 — Executive Overview: Is Northstar on target?
**For:** VP of Sales

Six KPI cards compare results with targets, with a monthly revenue and profit trend and slicers for date, province, category, sales channel and customer segment.

![Executive Overview](images/1_executive_overview.png)

## Page 2 — Diagnostic & Decision Support: Where to invest and what to fix?
**For:** E-commerce and logistics managers

Breaks down revenue by category, province and channel, ranks the top products by gross profit, and shows return rate and on-time delivery against their targets.

![Diagnostic & Decision Support](images/2_diagnostic_decision_support.png)

## Page 3 — What-If Scenario: What is a lower return rate worth?
**For:** VP of Sales and Operations

A slider tests target return rates from 5% to 10% and estimates the orders, revenue and profit recovered. Modelled values are shown in orange and observed values in teal, with the assumption, formula and limitation stated on the page.

![What-If Scenario](images/3_what_if_scenario.png)

---

## Key results

| KPI | Result | Target | Gap |
|---|---|---|---|
| Net Revenue | $629.85K | $2.76M | 77.2% below |
| Gross Profit | $170.91K | — | — |
| Profit Margin | 27.2% | 28.1% | 1.0 pp below |
| Average Order Value | $470.39 | — | — |
| Return Rate | 9.9% | 7.9% | 2.0 pp worse |
| On-Time Delivery | 53.8% | 90.0% | 36.2 pp below |

## Insights

1. **Delivery is the biggest operational problem.** On-time delivery is 53.8% against a 90% target, the largest gap of any rate KPI. Marketplace delivers on time only 40.8% of the time and Online 58.2%.
2. **Returns are above target in three of four categories.** Furniture (11.9%), Technology (11.4%) and Outdoor & Recreation (10.5%) exceed the 7.9% target. Only Office Supplies (5.6%) is below it.
3. **Two categories carry the business.** Furniture and Technology bring in 82.5% of net revenue.
4. **The revenue target should be reviewed.** The $2.76M target works out to about $76.8K a month, while monthly revenue never exceeds $30K, so the gap may reflect an unrealistic target rather than weak sales.

## Recommendations

1. **Review delivery on both Marketplace and Online.** Marketplace is the worst performer, but Online brings in the largest share of revenue (47.6%) and is also far below target.
2. **Fund a returns-reduction programme** for Furniture, Technology and Outdoor & Recreation. Reaching the 7.9% target would recover **up to 29 orders, $13,641 in revenue and $3,704 in profit** over three years, so the programme should cost less than that.

## What-if formula

```
orders recovered  = MAX(0, observed return rate − target) × return-eligible orders
revenue recovered = orders recovered × average order value
profit recovered  = revenue recovered × profit margin %

At the 7.9% target: (9.9% − 7.9%) × 1,489 = 29 orders
                    29 × $470.39 = $13,641
                    $13,641 × 27.2% = $3,704
```

**Limitation:** this is a gross estimate, not a forecast. It assumes returns can be prevented at no cost and that average order value and margin stay the same.

## Validation

- KPI totals reconciled to the SQL project's results under different filter combinations
- What-if inputs queried directly in DAX (147 returns ÷ 1,489 eligible orders = 9.87%) and outputs recalculated by hand
- Edge cases tested: a target at or above 9.9% returns zero; filtering to Office Supplies returns zero
- An outside user completed two tasks with the dashboard. They cleared a filter by deselecting the slicer instead of using the Reset button, so the button was redesigned with a solid fill to look clickable

## Using AI responsibly

An AI tool was used to draft candidate insights from **aggregated figures only** (no customer-level data). Each of the 11 statements was checked against a specific visual or calculation: **6 verified, 3 modified, 2 rejected**. For example, a claim that returns were caused by product quality was rejected because the data contains no return reasons.

## Data notes

- Store orders record no delivery days, so on-time delivery covers Online and Marketplace only
- 4 orders ($490) have no product record and are excluded from category views
