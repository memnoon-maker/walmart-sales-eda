# Walmart Weekly Sales: Trend, Holiday Effect and Forecast Variance

DSCP Final Project (EDA track). Live page: `https://memnoon-maker.github.io/walmart-sales-eda/`

## Objective
Answer four budgeting questions from 2.8 years of Walmart weekly sales (45 stores, 81 departments):
1. Is the business growing, and when in the year does revenue happen?
2. How much do holidays lift sales, and is the holiday flag reliable?
3. How concentrated is revenue across stores and departments?
4. How accurate is a "same week last year x growth" forecast, and why does it miss?

## Key findings
- Growth is small (-0.6% in 2011, +2.5% in 2012); seasonality drives the year.
- Thanksgiving week is +41% vs a normal week. The real Christmas peak (+69%) is the week **before** Christmas, which the data does not flag.
- 29 of 81 departments make 80% of sales.
- The naive 2012 forecast was 2.8% under actual (MAPE 3.2%): a stale growth rate plus Easter and 4 July shifting weeks.

## Writeup

This project uses 2.8 years of Walmart weekly sales (45 stores, 81 departments, from the Kaggle Walmart Recruiting competition) to answer four budgeting questions. I cleaned the data in pandas, flagged negative sales as returns, merged store type and size onto the weekly sales, and aggregated to company-level weekly totals.

Growth is small (-0.6% in 2011, +2.5% in 2012), so seasonality drives the year. Thanksgiving week is 41% above a normal week. The biggest peak is the week before Christmas (+69%), which the dataset's holiday flag does not mark, so the flag understates the holiday effect. Revenue is concentrated: 29 of 81 departments make 80% of sales.

I also tested a simple forecast, same week last year x growth. The 2012 forecast came in 2.8% under actual (MAPE 3.2%). The misses come from a stale growth rate and from Easter and 4 July moving between weeks.

Next step: rebuild the holiday flag to include the pre-Christmas week, align weeks to holiday dates instead of week numbers, and refit the growth rate to see how much of the error each fix removes.
## Flowchart
```mermaid
flowchart TD
    A[Load train.csv + stores.csv] --> B[Clean: parse dates, flag negative sales as returns]
    B --> C[Merge store type and size onto weekly sales]
    C --> D[Aggregate to company-level weekly totals]
    D --> E1[Q1 Trend and seasonality]
    D --> E2[Q2 Holiday effect]
    C --> E3[Q3 Concentration: Pareto]
    D --> E4[Q4 Forecast: same week last year x growth]
    E4 --> F[Variance analysis and MAPE]
    E1 & E2 & E3 & F --> G[Findings]
```

## Files
| File | What it is |
|---|---|
| `walmart_sales_eda.ipynb` | The analysis notebook |
| `notebook.html` | The notebook rendered as a web page |
| `index.html` | GitHub Pages landing page |
| `train.csv`, `stores.csv` | Data |
| `*.png` | Charts and flowchart |

## Run it
```
pip install pandas matplotlib jupyter
jupyter notebook walmart_sales_eda.ipynb
```

Data: Walmart Recruiting, Store Sales Forecasting (Kaggle).
