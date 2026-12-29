# Sunrise Coffee Chain | Commercial Performance Analysis

A three-page Power BI report developed for the **Onyx Data – DataDNA Challenge (October 2026)** to evaluate profitability, loyalty programme effectiveness, and trading performance across 60 UK coffee stores.

## Project Overview

I approached this case as a Senior Commercial Analyst reporting to the Chief Commercial Officer (CCO) of Sunrise Coffee Chain. The objective was to identify where the business generates profit, where profitability is under pressure, and what commercial decisions the data can support.

- **Period:** 2023–2024
- **Market:** United Kingdom
- **Coverage:** 60 stores
- **Currency:** GBP (£)
- **Tool:** Microsoft Power BI Desktop

[View the full three-page Power BI report (PDF)](./coffee%20analytics_arannayava_pdf.pdf)

## Business Questions

- Which regions and store formats deliver the strongest profitability?
- Where do operating costs and loss-making store-months indicate opportunities for improvement?
- How much revenue comes from loyalty members, and where are rewards relatively expensive?
- How do product mix, weekends, bank holidays and seasonal patterns affect trading performance?

## Analytical Approach

1. Reviewed the business brief and inspected the data before building visuals.
2. Established relationships between the relevant tables in the Power BI data model.
3. Developed DAX measures for KPIs and analysis without creating calculated columns.
4. Used total net profit divided by total revenue to calculate overall net profit margin rather than averaging monthly margin percentages.
5. Treated the daily trading table as a sample and used it for averages and shares, not full-business revenue totals.
6. Built three interactive report pages with slicers, page navigation and conditional formatting.

The core margin calculation follows this DAX pattern (using illustrative measure names):

```dax
Net Profit Margin % =
DIVIDE([Net Profit], [Total Revenue])
```

This produces a revenue-weighted margin at the selected filter context and avoids the distortion of averaging percentages across periods or stores.

## Executive KPI Summary

| KPI | Result |
| --- | ---: |
| Total Revenue | £89.69M |
| Net Profit | £16.88M |
| Net Profit Margin | 18.82% |
| Rent as % of Revenue | 10.37% |
| Loss-making Store-Months | 11.39% |
| Average Loyalty Adoption | 33.3% |
| Loyalty Member Revenue | £29.77M |
| Loyalty Revenue Share | 33.2% |
| Loyalty Redemption Cost | £1.73M |
| Redemption Cost as % of Member Revenue | 5.8% |

## Report Pages and Key Findings

### 1. Store, Format and Region Profitability Review

Evaluates regional profitability, store formats, rent, monthly profit trends and the largest store-level profit movements.

- Northern Ireland achieved the highest regional net profit margin (28.43%), while London recorded the lowest (8.45%) — a gap of approximately 20 percentage points.
- Around 11.39% of store-months were loss-making.
- Rent accounted for 10.37% of revenue across the chain.
- Transport-Hub showed a higher observed margin than High-Street, but only two stores represent the Transport-Hub format, limiting the reliability of this comparison.

**Business implication:** Prioritise a store-level review of London's cost structure and loss-making locations before making decisions about restructuring or expansion.

### 2. Loyalty Programme Effectiveness Review

Examines loyalty adoption, member revenue share, basket size, reward costs and differences across regions.

- Loyalty members generated £29.77M, representing 33.2% of total revenue.
- Rewards cost £1.73M, equivalent to 5.8% of member revenue.
- Scotland recorded the highest regional reward cost rate (11.0%), alongside relatively low loyalty adoption (17.5%).
- The report shows a close relationship between loyalty adoption and member revenue share, but no clear positive pattern between adoption and basket size.
- Member revenue less redemption cost was £28.04M. This is an accounting proxy, not incremental revenue or loyalty programme profit.

**Business implication:** Review reward economics in Scotland and test whether targeted incentives generate incremental purchases before adjusting the programme across all regions.

### 3. Trading Mix & Seasonal Performance

Investigates product revenue shares, category margins, average trading-day revenue and monthly profit patterns.

| Trading Metric | Result |
| --- | ---: |
| Gross Margin | 62.97% |
| Espresso Revenue Share | 45.70% |
| Food Revenue Share | 26.07% |
| Filter Coffee Revenue Share | 19.19% |
| Retail Beans Revenue Share | 9.05% |

- High-Street average weekend revenue was approximately 24% lower than weekday revenue.
- Average bank-holiday revenue was approximately 35% lower than on standard trading days.
- July moved from the highest-profit month in 2023 (£807.7K) to the lowest-profit month in 2024 (£611.2K).
- Filter coffee showed the highest reported category margin (88.3%).

**Business implication:** Use historical trading-day averages to inform staffing, stock planning and promotional tests. Avoid assuming that the best-performing months will repeat each year.

## Recommendations

| Priority | Recommended Action | KPI to Monitor |
| --- | --- | --- |
| 1 | Investigate London's store-level operating costs and profitability. | Net profit margin, rent-to-revenue ratio |
| 2 | Review loyalty reward efficiency in Scotland and test revised offers. | Redemption cost %, incremental contribution |
| 3 | Adjust staffing and inventory planning for weekends and bank holidays. | Revenue per labour hour, waste, gross margin |
| 4 | Monitor monthly profitability against the previous year and operational context. | Monthly net profit, year-over-year profit change |

## Limitations

- **Small format sample:** Transport-Hub contains only two stores, so its higher observed margin should not be generalised to future locations.
- **Loyalty incrementality:** Member revenue less reward cost is an upper-bound revenue proxy, not proven incremental value. Members may have made purchases without the programme. A controlled test and additional cost information would be needed to estimate its true incremental contribution.
- **Daily trading sample:** Sample-derived averages and shares are not equivalent to full-period totals.
- **Seasonality:** Two years of data are insufficient to establish stable long-term seasonal patterns.
- **Causality:** Observed relationships, such as the association between rent and revenue, do not establish a causal effect.

## Tools and Techniques

- Power BI Desktop
- Data modelling and table relationships
- DAX measures and ratio-based KPIs
- KPI cards, bar charts, line charts and scatter plots
- Matrix visuals, heat maps and conditional formatting
- Interactive slicers and report page navigation

## How to View

Open the PDF linked above for a static preview of all three report pages. If the Power BI Desktop (.pbix) file is available in the repository, open it in Power BI Desktop to explore the interactive filters and navigation.

## Acknowledgements

Case and dataset: Onyx Data – DataDNA Challenge, October 2026.

## Author

**Arannayava Debnath**  
Data Analytics & Business Intelligence

[GitHub](https://github.com/aranna20) | [LinkedIn](https://www.linkedin.com/in/arannayava-debnath-881416323/)
