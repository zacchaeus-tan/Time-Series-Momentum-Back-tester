# Time-Series Momentum Back-tester

A long/short time-series momentum (TSMOM) back-test on six ETFs (SPY, QQQ, EEM, TLT, IEF, GLD), 3 Jan 2005 to 5 Mar 2026, in [`tsmom_backtest.ipynb`](tsmom_backtest.ipynb). An [extension](#extension-volatility-targeting-out-of-sample-test-energy-etfs) adds volatility targeting, an out-of-sample test and two energy ETFs (USO, UNG).

## Method
- **Signal:** sign of the trailing `lookback`-day return. Long if positive, short if negative.
- **Execution:** the signal is shifted one day (`signal.shift(1)`), so a position is held the day after the signal forms. This avoids look-ahead bias.
- **Costs:** 2 bps per unit of turnover.
- **Portfolio:** equal weight across the six assets.
- **Lookbacks compared:** 20, 60, 120, 252 trading days.
- **Data:** Yahoo Finance via `yfinance`, adjusted prices, end date pinned to `2026-03-06` (exclusive) for reproducibility.

## Results (net of costs, full period)

| Lookback | Total return | CAGR | Vol | Sharpe | Max drawdown | Avg daily turnover |
|---|---|---|---|---|---|---|
| 20 | 20.28% | 0.88% | 11.59% | 0.13 | -23.41% | 0.19 |
| 60 | 75.02% | 2.68% | 11.30% | 0.29 | -29.95% | 0.10 |
| **120** | **138.61%** | **4.20%** | **11.21%** | **0.42** | **-19.87%** | **0.06** |
| 252 | 80.04% | 2.82% | 10.66% | 0.31 | -31.42% | 0.04 |

> **In-sample caveat:** the 120-day lookback is the one with the highest Sharpe over the whole sample, so these figures are in-sample and optimistic. The [extension](#extension-volatility-targeting-out-of-sample-test-energy-etfs) below chooses the lookback on 2008-2015 only and tests it on 2016-2026.

### Against buy-and-hold benchmarks

The fair benchmark is an equal-weighted, daily-rebalanced buy-and-hold of the same six ETFs. It beat the best TSMOM lookback on both CAGR and Sharpe. TSMOM's one edge was a shallower max drawdown.

| | CAGR | Vol | Sharpe | Max drawdown |
|---|---|---|---|---|
| TSMOM, 120-day (net) | 4.20% | 11.21% | 0.42 | -19.87% |
| Equal-weight buy-and-hold (6 ETFs) | 9.63% | 11.13% | 0.88 | -29.02% |
| SPY buy-and-hold | 10.56% | 19.00% | 0.62 | -55.19% |

![TSMOM vs benchmarks](images/tsmom_vs_benchmarks.png)

### 60-day signal vs buy-and-hold, per asset

The 60-day signal returned less than buy-and-hold on all six assets. It cut max drawdown on only three: SPY, TLT and QQQ. It was worse on GLD, IEF and EEM.

| Asset | TS final | B&H final | TS CAGR % | B&H CAGR % | TS Sharpe | B&H Sharpe | TS MDD % | B&H MDD % |
|---|---|---|---|---|---|---|---|---|
| SPY | 2.15 | 8.35 | 3.68 | 10.56 | 0.29 | 0.62 | -28.40 | -55.19 |
| GLD | 1.98 | 10.84 | 3.28 | 11.93 | 0.27 | 0.72 | -54.26 | -45.56 |
| TLT | 1.21 | 1.98 | 0.92 | 3.30 | 0.14 | 0.29 | -36.95 | -48.35 |
| QQQ | 1.17 | 18.07 | 0.76 | 14.68 | 0.14 | 0.74 | -43.97 | -53.40 |
| IEF | 1.07 | 1.99 | 0.33 | 3.32 | 0.08 | 0.52 | -26.01 | -23.92 |
| EEM | 1.00 | 3.96 | 0.00 | 6.73 | 0.14 | 0.37 | -73.77 | -66.43 |

![Per-asset TSMOM vs buy-and-hold](images/per_asset_vs_buy_hold.png)

### Equity curves and drawdowns
![Equity curves](images/equity_curves.png)
![Drawdowns](images/drawdowns.png)

## Extension: volatility targeting, out-of-sample test, energy ETFs

Three changes, in the last section of the notebook:

1. **Volatility targeting.** Each asset is scaled to 10% annualised volatility using its trailing 60-day volatility, capped at 3x, as in Moskowitz, Ooi & Pedersen (2012). Like the signal, the vol estimate is lagged one day. Without this, the equal-dollar portfolio is driven mostly by its most volatile assets.
2. **Out-of-sample test.** The lookback is chosen by Sharpe on **2008-2015 only**. It is then run once on **2016 to 5 Mar 2026**.
3. **Energy.** Crude oil (USO, from Apr 2006) and natural gas (UNG, from Apr 2007) join the six ETFs, for eight in all.

The main benchmark is long-only on the same eight ETFs **with the same volatility scaling**. Any difference between the two then comes from the trend signal, not from the risk weighting.

### Training period, 2008-2015 (net of costs)

| Lookback | CAGR | Vol | Sharpe | Max drawdown |
|---|---|---|---|---|
| 20 | 1.4% | 5.4% | 0.29 | -7.7% |
| 60 | 2.6% | 5.3% | 0.51 | -7.5% |
| **120** | **3.6%** | **5.2%** | **0.70** | **-5.9%** |
| 252 | 2.8% | 4.6% | 0.63 | -7.0% |

The 120-day lookback was chosen on the training data. Over these years the vol-targeted buy-and-hold made a Sharpe of only 0.35, because oil and gas fell hard.

### Out-of-sample, 2016 to Mar 2026

| | CAGR | Vol | Sharpe | Max drawdown |
|---|---|---|---|---|
| TSMOM, 120-day, vol-targeted (net) | 4.2% | 5.0% | 0.85 | -6.4% |
| Buy-and-hold, vol-targeted (8 ETFs) | 5.4% | 5.4% | 1.01 | -10.3% |
| Buy-and-hold, equal-weight (8 ETFs) | 7.3% | 12.8% | 0.62 | -21.9% |

Out of sample the strategy still trails the like-for-like buy-and-hold on return and Sharpe, but its worst drawdown is about a third smaller. Its best stretch was 2022, when stocks and bonds fell together. The signal was short TLT and IEF all year and short SPY on about 70% of days, so it held its value while buy-and-hold fell.

For reference only, the other lookbacks' test Sharpes were 0.26 (20), 0.73 (60) and 0.39 (252). The lookback chosen on training data also happened to be the best one on the test data. That was luck, and a different split could have ranked them differently.

![Out-of-sample TSMOM vs buy-and-hold](images/oos_vol_targeted.png)

### Energy: trend or roll loss?

| Asset | B&H CAGR (full) | Days short | TS Sharpe, train | TS Sharpe, test |
|---|---|---|---|---|
| USO | -8.4% | 49% | 0.39 | -0.16 |
| UNG | -28.4% | 72% | 0.45 | 0.33 |

USO and UNG hold front-month futures and roll them every month. When later contracts cost more than the expiring one (contango), each roll loses money, so the ETF falls even if spot prices don't. That shows up as a long, steady downtrend, which the signal shorts: it was short UNG on 72% of days. Part of what TSMOM earns on these two is the long holders' roll loss, not trend in gas or oil prices. On USO the edge vanished out of sample. A cleaner test would use continuous futures with explicit roll returns.

## Run it
```bash
python3 -m venv .venv && source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter notebook tsmom_backtest.ipynb
```

Yahoo revises adjusted prices over time, so a re-run can differ from the tables above in the second decimal place.

## Limitations
- In the original section the lookback is selected in-sample. The extension fixes this with a single train/test split, not a rolling walk-forward.
- Costs are a flat 2 bps per unit of turnover. There is no slippage, borrow cost or financing cost for the leverage that vol targeting puts on the bond ETFs.
- Energy exposure is through ETFs, so roll costs are mixed into the returns (see above).
- Volatility is an equal-weighted average of per-asset 10% targets. That gives about 5% portfolio vol, because the assets partly offset each other. Sharpe does not depend on that level; CAGR and drawdown do.
