# Who Really Drives the Revenue? Customer Segmentation on 1M+ Retail Transactions

![Python](https://img.shields.io/badge/Python-3.9+-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-K--Means-F7931E?logo=scikitlearn&logoColor=white)

> **20% of customers generate 73.5% of revenue, three of the four biggest accounts are outside the UK, and four loyal accounts worth about £189K quietly stopped ordering.**

Real UK online-retailer data (Dec 2009 to Dec 2011, [Online Retail II](https://www.kaggle.com/datasets/lakshmi25npathi/online-retail-dataset)): 1.07M invoice lines, 5,942 identified customers, 43 countries.
Most of the work was cleaning: the raw file hides a duplicated week, orders cancelled within minutes, and thousands of lines that are not sales.

![Revenue share by segment](outputs/segments.png)

## Pipeline

```mermaid
flowchart LR
    A[Raw CSV<br/>1,067,371 lines] --> B[Remove duplicated<br/>1-9 Dec 2010 load]
    B --> C[Flag zero prices,<br/>fee codes, vouchers]
    C --> D[Match cancelled orders<br/>986 pairs]
    D --> E[Clean sales view<br/>1,031,029 lines<br/>£18.98M net revenue]
    E --> F[RFM features<br/>5,836 customers]
    F --> G[K-Means k = 4]
    G --> H[Segments + actions]
```

## Data cleaning: what was hiding in the data

Every rule is a flag column, so nothing is irreversible. Only the duplicated load is removed.

| Trap | What I did |
|---|---|
| **A week loaded twice** (1 to 9 Dec 2010; every row had a twin) | Kept one load (-22,523 rows). Not `drop_duplicates()`, which would also wipe about 300 genuine repeated lines |
| **Orders cancelled within minutes** (+80,995 and -80,995 units, same customer, product and price) | Matched 986 sale and cancellation pairs within an hour and excluded both sides |
| **Rows that aren't sales** (manual entries, postage, Amazon fees, bad debt; top "prices" of £38,970 and up) | Flagged and excluded fee and adjustment codes |
| **Zero prices and missing descriptions** | Every missing description had price zero, so the price filter handled it |
| **22.8% missing Customer ID** | Real guest sales: kept for revenue, excluded only from customer-level work |
| **Large quantities** (6.45% of lines above the IQR cutoff) | Kept, these are wholesale orders |

## Key findings

![Revenue concentration](outputs/concentration.png)

![Top accounts](outputs/top_accounts.png)

- **Concentration:** the top 1% of customers carry 31% of revenue and the top 20% carry 77%.
- **Overseas risk:** two Irish accounts hold 98% of Ireland's revenue, and one account is 95% of the Netherlands. Ireland's 26% decline is mostly one customer buying less.
- **Quiet loyal accounts:** four regular accounts (about £189K) have been silent for 276 to 632 days, far beyond their own longest-ever gap of 28 to 73 days.
- **Countries:** the UK is about 85% of revenue. Germany and France are broad markets (about 100 customers each). The 15 smallest countries add up to 0.22% of revenue. Country figures are from an earlier cleaning pass, so treat them as approximate.
- **Seasonality:** every major country peaks in October and November.

## Model: K-Means segmentation

Features: recency, frequency and net revenue, log-scaled and standardised, for 5,836 customers. k = 4 was chosen from 2 to 8 (silhouette 0.364 at k = 4).

| Segment | Customers | Revenue | Action |
|---|---|---|---|
| **Core high-value** | 1,182 (20%) | 73.5% | Protect; named owners for the largest accounts |
| **Cooling mid-value** | 1,450 (25%) | 16.5% | Win-back campaign |
| **Recent light buyers** | 1,250 (21%) | 6.3% | Nudge towards a repeat order |
| **Lapsed one-timers** | 1,954 (33%) | 3.7% | Cheap automated outreach only |

**How I checked it** (clustering has no accuracy score): silhouette 0.364 (groups overlap at the edges, as customer behaviour does); a different seed gave almost the same clusters (adjusted Rand 0.999); and a rule-based RFM baseline agrees at the extremes (82% of its Champions land in Core high-value). K-Means also splits the rule-based "Loyal" group into two different behaviours.

## Mistakes I caught

- **A "loyal" customer who wasn't:** customer 16446 showed £168K from 2 orders. It was an 80,995-unit order cancelled 12 minutes later.
- **My first cancellation matching ignored price** and linked a cancellation to the wrong sale. Adding `Price` to the match key fixed it.
- **A "country preference" that was one buyer:** I added a customer-count check before calling any product pattern a preference.

## Limitations

Revenue is not profit, and the data has no costs, shops or states, so it can't show that a country loses money. The model covers identified customers only (guest checkouts and negative-revenue customers make up about 13% of net revenue). It uses three features, and two years of data make growth rates signals, not forecasts.

## Run it

```bash
pip install -r requirements.txt
# download the CSV from Kaggle into data/raw/, then:
python src/clean.py data/raw/online_retail_II.csv data/processed/online_retail_flagged.csv
python src/segment.py data/processed/online_retail_flagged.csv outputs/customer_segments.csv
```

Expected from the cleaning step: 1,044,848 rows after the overlap, 986 reversed pairs, 1,031,029 lines in the sales view, £18,981,127 net revenue.

**Next steps:** weekday and hour patterns, a churn model with a time split, and a pilot win-back campaign with a control group.
