# Public Data Package for the Hog Supply Chain Paper

## Package purpose

This package is prepared for public archiving together with the manuscript on feed cost shocks and profitability pressure in China's hog supply chain.

## Folder structure

- `raw/`: raw data exported from the original Excel files into open CSV format
- `processed/`: analytical dataset used in the manuscript
- `metadata/`: variable dictionary and data quality files
- `docs/`: repository-facing documentation

## Included datasets

1. `raw/monthly_raw.csv`
   - Source: `变量数据表.xlsx`
   - Frequency: monthly
   - Coverage: 2015-01 to 2025-12
   - Observations: 132

2. `raw/annual_cost_profit_raw.csv`
   - Source: `生猪养殖成本与收益.xlsx`
   - Frequency: annual
   - Coverage: 2015 to 2025
   - Observations: 11

3. `processed/monthly_panel.csv`
   - Description: analysis-ready monthly panel used for descriptive statistics, unit root tests, bounds tests, NARDL estimation, and rolling-window analysis

## Data cleaning and harmonization

- Monthly date labels were converted from Chinese strings such as `2015年1月` to ISO-like month identifiers in the form `YYYY-MM`.
- Original units were retained in the raw exports.
- The processed dataset includes derived variables, including log transformations, month-over-month growth rates, year-over-year growth rates, a feed cost index, a hog-to-feed ratio, and a profit pressure proxy.
- Annual cost and profit data were merged to the monthly panel by year for contextual analysis. Because these variables are annual, they repeat within each year in the processed monthly file.

## Data quality notes

- No missing values were identified in the monthly core price series.
- Units differ across variables: hog, piglet, and compound feed prices are reported in yuan/kg, whereas soymeal, corn, and wheat prices are reported in yuan/ton.
- Negative annual profit values are retained because they represent economically meaningful loss years.
- Extreme values identified by IQR rules mostly correspond to actual cyclical peaks and troughs in the hog market and were not removed.

## Suggested repository metadata

- Title: Data for "Feed Cost Shocks and Profitability Pressure in China's Hog Supply Chain: Evidence From a NARDL Analysis"
- Creators: replace with author names
- Description: Monthly and annual price, cost, and profitability data used to analyze feed cost transmission and supply-chain resilience in China's hog sector.
- Keywords: hog supply chain; feed cost shocks; profitability pressure; piglet prices; compound feed; NARDL; sustainable food systems
- License: choose the repository license that matches your sharing preference

## Citation note

If the repository assigns a DOI, cite the repository DOI in the article's data availability statement and reference list.
