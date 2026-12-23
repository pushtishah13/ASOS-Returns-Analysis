# ASOS returns analysis

**Pushti Shah** · Business analysis case study · Tableau and Excel

[Download the Tableau workbook](ASOS_Returns_Analysis_and_Impact_Simulator.twbx) · [Read the report](ASOS_Returns_Analysis.pdf) · [Download the 25-second walkthrough](dashboard-walkthrough.mov) · [Download the Excel analysis](ASOS_GraphReturns.xlsx) · [Compare 21 scenarios](scenarios.csv)

## Which product should the team investigate first?

If the goal is to reduce the number of items staff process, **start with Product J**. Its return rate was lower than Product B’s, but customers bought it about three times as often. A 5% reduction in Product J returns could prevent an estimated **10,556 more returns** than the same reduction in Product B.

| Product type | Purchases | Returns | Return rate | Fewer returns at 5% |
|---|---:|---:|---:|---:|
| Product J | 882,629 | 420,872 | 47.68% | 21,044 |
| Product B | 293,736 | 209,756 | 71.41% | 10,488 |
| Jeans | 171,244 | 114,318 | 66.76% | 5,716 |

Each row models a separate intervention at constant purchase volume. If costs are comparable, Product B would need a reduction of about **10.03%** to match a 5% reduction in Product J.

## Excel analysis

I built four PivotTables to compare returns by **product type**, **brand**, **price band** and **shipping group**. Start on the **Review** sheet for overall figures, then open the four analysis sheets to compare each group’s return volume and rate. The **Groups** sheet contains the underlying data, and **Sources** documents its origin and coverage.

## Explore the dashboards

Open the packaged workbook in Tableau. It includes the data extract and a copy of the grouped data. Use the navigation bar to switch views. To explore a product, select its bar in the cumulative contribution chart on **Return Drivers** and inspect the updated brand breakdown and heatmap. Clear the selection before comparing other products.

In **Impact Simulator**, move the slider from 5% to 7%. The estimated number of avoided returns rises from 77,630 to 108,682. The simulator applies the same relative reduction across all product groups.

### 1. Executive overview

The September–November 2021 research sample contains **2,829,499 purchases** and **1,552,593 returns**. The priority matrix compares how often customers returned a product with the volume of returns staff handled.

![Executive overview comparing return rates across price bands and shipping groups, with a product priority matrix](executive-overview.png)

### 2. Return drivers

Product B at £100 and above had the highest observed return rate at **81.66%**. A 5% reduction in that segment would avoid about 230 returns. For Product J in the £15 to under £30 band, the same reduction would avoid about **8,206**. That band alone accounted for 39% of Product J returns.

![Return drivers showing brand volumes, product and price combinations, and cumulative return share](return-drivers.png)

### 3. Impact simulator

The simulator holds purchase volume constant. A 5% reduction takes the return rate from 54.87% to 52.13%, a drop of **2.74 percentage points**.

| Reduction | Returns avoided | Projected returns | Projected return rate |
|---:|---:|---:|---:|
| 0% | 0 | 1,552,593 | 54.87% |
| 5% | 77,630 | 1,474,963 | 52.13% |
| 7% | 108,682 | 1,443,911 | 51.03% |
| 10% | 155,259 | 1,397,334 | 49.38% |
| 20% | 310,519 | 1,242,074 | 43.90% |

![Impact simulator showing 77,630 fewer returns under a hypothetical 5% reduction](impact-simulator.png)

**Reading the simulator.** The bar chart subtitle is fixed at the 5% example. For other settings, use the live **Scenario Impact** panel. At 7% it shows a drop of 3.84 percentage points, as seen at 00:22 in the walkthrough.

## Proposed pilot

1. Check whether current sales and returns still support prioritising Product J in the £15 to under £30 band.
2. Review customer return reasons. If fit is a frequent issue, randomly show eligible shoppers either the current product page or a version with clearer measurements.
3. After the return window closes, compare returns per 100 purchases, conversion and items kept per visitor. Estimate handling costs before deciding whether to expand the test.

## How to check the figures

- **Baseline.** Sum Purchases and Returns in the Excel workbook’s Groups sheet. Divide total returns by total purchases. The 6,236 rows are groups of purchase events.
- **Coverage.** Product details cover 67.26% of purchases. The top five product types account for 83.1% of the 1,037,698 matched returns and 55.55% of all returns. The simulator includes unmatched purchases in the overall totals and excludes them from the product bars.
- **Scenarios.** Multiply the starting return count by the selected percentage and round to whole items. Subtract avoided returns from the starting count, then divide by purchases. The CSV includes 0% through 20% in one-point steps. Its final three columns represent separate, overlapping alternatives and should never be added together.

## Data source and scope

McGowan et al., ASOS and University College London. [GraphReturns research dataset](https://osf.io/c793h/) (2022) · [Research paper](https://arxiv.org/abs/2302.14096) (2023) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The grouped workbook combines six source files, matches attributes within each research split and omits personal identifiers. The researchers selected customers with a history of returns, so the sample cannot establish ASOS’s company-wide return rate. Return reasons and operating costs are unavailable. All scenarios are hypothetical.

*Independent portfolio project. No affiliation with ASOS.*
