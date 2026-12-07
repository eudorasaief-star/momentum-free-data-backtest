# Does Free Data Distort a Momentum Backtest?

Most people who backtest stock strategies use free price data, which only has companies that still exist. This project measures how much that distorts a standard strategy: **12-1 momentum** (buy the past year's winners, short the losers, skipping the most recent month) on US large caps, from Feb 2000.

The free-data version uses Yahoo prices for today's S&P 500 members. The threshold for a meaningful distortion (1.5% a year) and the decision rule were fixed before any results were computed.

## Results

**Headline benchmark: CRSP.** The same strategy code is run on CRSP's *historical* S&P 500 members, including stocks that were later delisted, with their delisting returns. The universe and construction are the same, and there is no survivorship, so the gap measures the survivorship bias of free data.

| Momentum gap, % a year (95% range) | Feb 2000 – Dec 2025 | Feb 2011 – Dec 2025 |
|---|---|---|
| **Free data vs CRSP S&P 500 (headline)** | **−0.3** (−2.8 to +2.2) | **0.0** (−2.4 to +2.4) |
| CRSP S&P 500 vs French (universe + construction) | −2.7 (−4.8 to −0.7) | −1.8 (−4.1 to +0.5) |

- **Verdict: inconclusive.** The estimate is close to zero, but the 95% range is wider than ±1.5% a year, so free data can't be called good enough. The distortion of long-short momentum is at most about 2.8% a year either way.
- **The stock-level bias is large, and it cancels.** Free data's winners beat CRSP's winners by 7.3% a year, and its losers beat CRSP's losers by 7.6%. Survivorship lifts both legs by about the same amount, so it mostly cancels in winners minus losers. A long-only backtest on today's members would be far more distorted than this long-short one.
- **Momentum is weak in big US stocks since 2000 in any data.** CRSP S&P 500 momentum earns −0.07% a month (t = −0.26).
- Delisting check: 506 securities left CRSP. 439 were mergers, averaging +2.1% in their final month, and 58 were failures, averaging −62%. The delisting rule was written down before the final run, and changing its assumptions moves the gap by at most 0.02% a year.

**Pre-registered benchmark: Kenneth French.** This was the comparison fixed in advance, so it is reported as it came out:

| | Gap vs French EW, % a year | 95% range |
|---|---|---|
| Free data vs French (pre-registered), Feb 2000 – Sep 2026 | −2.8 | −5.7 to +0.1 |

The CRSP run shows that this gap is mostly a **universe and construction** difference, not survivorship. French's "Big" group is every stock above the NYSE median, sorted on NYSE breakpoints. The gap splits roughly into survivorship (−0.3) plus universe and construction (−2.7).

*Exploratory (designed after seeing the main result):* rebuilding the past index from Wikipedia's change list shows that Yahoo covers about 57% of the 1999 index, against about 98% today. Checked against CRSP, that rebuilt list matches 95% or more from 2010 on. Before 2010 it is incomplete.

## Run it

Open `momentum_free_data_backtest.ipynb` in Google Colab and choose Runtime → Run all. It downloads everything, which takes 10–15 minutes. To reproduce the exact numbers, upload the saved `data/` files when it asks.

Section 7 needs a WRDS login (CRSP is licensed). Leave the username blank and it is skipped; everything else still runs. Its outputs are cleared in this repository because they contain CRSP data.

| Section | What it does |
|---|---|
| 0–1 | Code and the settings fixed in advance |
| 2 | Data: today's S&P 500 list, Yahoo prices, French's file, stocks-per-leg chart, data checks |
| 3 | **Pre-registered result:** free data vs French, gap, verdict, gap over time |
| 4 | *Exploratory:* which leg and which years drive the gap, and an index-join filter |
| 5 | *Exploratory:* historical S&P 500 membership |
| 7 | **Headline: CRSP benchmark.** The same strategy on CRSP's historical S&P 500 with delisting returns, a pre-stated delisting rule with a case list and robustness bounds, and a check of the Wikipedia membership list |
| 8 | Limits |

## Limits

- The CRSP gap still includes Yahoo-vs-CRSP price differences for the same stock. CRSP's monthly file ends earlier than French's (Dec 2025), so the CRSP windows are shorter.
- Wikipedia's list of index changes is incomplete before 2010–2011.
- Equal weights, because Yahoo has no historical share counts. Breakpoints come from this universe, not NYSE-wide.

## Data sources

- Kenneth R. French Data Library: *6 Portfolios Formed on Size and Momentum (2 x 3)*
- Yahoo Finance, through `yfinance`
- Wikipedia: *List of S&P 500 companies*, current list and a past revision of its change list
- CRSP US Stock and S&P 500 constituents, through WRDS (licensed; not included)

WRDS/CRSP data is never written to disk or committed, because WRDS terms forbid sharing it. `.gitignore` excludes `data/`.
