# Does Free Data Distort a Momentum Backtest?

Most people who backtest stock strategies use free price data, which only has companies that still exist. This project measures how much that distorts a standard strategy: **12-1 momentum** (buy the past year's winners, short the losers, skipping the most recent month) on US large caps, Feb 2000 – Sep 2026.

The free-data version (Yahoo prices for today's S&P 500 members) is compared with **Kenneth French's survivorship-free version**, built from CRSP, which includes delisted stocks. The threshold for a meaningful distortion (1.5% a year) and the decision rule were fixed before any results were computed.

## Results

| | Gap vs French, % a year | 95% range |
|---|---|---|
| **Main result (pre-registered)** | **−2.8** | −5.7 to +0.1 |

- **Verdict: inconclusive.** The distortion is at most 5.7% a year. Free data does *not* overstate big-stock momentum by 1.5% a year or more (t = −2.94).
- Big-stock momentum since 2000 is weak in any data: French's own equal-weighted version averages 0.20% a month (t = 0.74).
- *Exploratory (designed after seeing the main result):*
  - Today's members beat French's portfolios by 7–10% a year **in both legs**. Long-short momentum cancels most of that, so a long-only backtest on today's members is far more distorted than a momentum one.
  - Rebuilding the actual past index from Wikipedia's change list shows Yahoo covers about 57% of the 1999 index, against about 98% today. From 2011, where that list is complete, using the right list removes nearly all of the winners' bias and most of the losers'.

## Run it

Open `momentum_free_data_backtest.ipynb` in Google Colab and choose Runtime → Run all. It downloads everything, which takes 10–15 minutes. To reproduce the exact numbers, upload the saved `data/` files when it asks.

| Section | What it does |
|---|---|
| 0–1 | Code and the settings fixed in advance |
| 2 | Data: today's S&P 500 list, Yahoo prices, French's file, stocks-per-leg chart, data checks |
| 3 | **Main result:** momentum returns, gap, verdict, gap over time |
| 4 | *Exploratory:* which leg and which years drive the gap, and an index-join filter |
| 5 | *Exploratory:* historical S&P 500 membership |
| 6 | Limits |

## Limits

- The gap mixes survivorship with a universe difference: the S&P 500 against French's "Big" group, everything above the NYSE median. Free data can't separate the two. Only CRSP can.
- Wikipedia's list of index changes is incomplete before 2011.
- Equal weights, because Yahoo has no historical share counts. Breakpoints come from this universe, not NYSE-wide.

## Data sources

- Kenneth R. French Data Library: *6 Portfolios Formed on Size and Momentum (2 x 3)*
- Yahoo Finance, through `yfinance`
- Wikipedia: *List of S&P 500 companies*, current list and a past revision of its change list

`archive/` holds the earlier step-by-step notebooks.
