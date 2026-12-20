# Paper trading lab

**Simulated money only.** Ten rule-based strategies, each starting with an imaginary €10. No broker is connected and no real order is ever placed. This is an experiment, not investment advice.

_Last updated: 2026-12-20 14:21 UTC. Updated automatically by GitHub Actions._

## Live paper portfolio (record started 2026-11-13 03:54 UTC)

**Strategies: €100.00 → €95.97 (-4.0%)**  
**Just holding each benchmark: €100.00 → €91.25 (-8.8%)**

| # | Strategy | €10 is now | Hold instead | Holding now | Waiting order | Fills |
|---|---|---|---|---|---|---|
| 1 | Bitcoin trend following (50/200-day) | €7.02 (-29.8%) | €6.77 BTC | cash |  | 2 |
| 2 | Ether 20-day breakout | €10.00 (+0.0%) | €7.99 ETH | cash |  | 0 |
| 3 | Bitcoin intraday mean reversion (hourly) | €9.95 (-0.5%) | €6.95 BTC | BTC +100% | yes | 34 |
| 4 | S&P 500 ETF buy and hold (benchmark) | €9.92 (-0.8%) | €9.93 SPY | SPY +100% |  | 1 |
| 5 | ETF rotation, top 2 of 5, monthly | €9.78 (-2.2%) | €9.93 SPY | EFA +49%, SPY +51% |  | 2 |
| 6 | Stock momentum, top 3 of 12, monthly | €9.41 (-5.9%) | €9.93 SPY | BRK +34%, JNJ +33%, WMT +33% |  | 2 |
| 7 | Short-term mean reversion on S&P 500 ETF | €10.40 (+4.0%) | €9.93 SPY | cash |  | 4 |
| 8 | Futures trend, S&P / gold / oil, long-short | €9.72 (-2.8%) | €9.93 SPY | BZ -33%, ES +33%, GC -33% | yes | 13 |
| 9 | Covered call on S&P 500 ETF (model-priced) | €9.83 (-1.7%) | €9.93 SPY | shares + short call, strike 658.50, 17 trading days left |  | 2 |
| 10 | Cash-secured put on S&P 500 ETF (model-priced) | €9.95 (-0.5%) | €9.93 SPY | cash + short put, strike 632.67, 17 trading days left |  | 2 |

Risk-adjusted comparison (Sharpe, worst drop) appears once 30 daily values are recorded (25 so far).

Each strategy started in cash. "Hold instead" is €10 put into that strategy's benchmark at the same moment. Judge a strategy by its number of fills and its result against that benchmark, not by elapsed time alone: a monthly rule produces about 12 decisions a year.

### Orders waiting to be filled

Recorded now, filled at the close of the next finished price bar.

| Order | Recorded (UTC) | Instruction |
|---|---|---|
| btc_intraday-00039 | 2026-12-20 14:21 | all cash |
| futures_trend-00014 | 2026-12-19 05:39 | BZ -33%, ES -33%, GC -33% |

### Latest fills

| Order | Bar closed (UTC) | Action | Asset | Price | Value | Fee |
|---|---|---|---|---|---|---|
| btc_intraday-00038 | 2026-12-20 06:00 | BUY | BTC | 43,551.6410 | €9.82 | €0.0294 |
| spy_rsi2-00005 | 2026-12-18 21:30 | SELL | SPY | 677.8588 | €10.41 | €0.0104 |
| futures_trend-00013 | 2026-12-18 21:30 | SELL | BZ | 82.2220 | €0.05 | €0.0000 |
| futures_trend-00013 | 2026-12-18 21:30 | SELL | GC | 3,424.8465 | €0.07 | €0.0000 |
| futures_trend-00013 | 2026-12-18 21:30 | BUY | ES | 6,870.9404 | €6.56 | €0.0033 |
| btc_intraday-00037 | 2026-12-18 20:00 | SELL | BTC | 42,799.9880 | €9.87 | €0.0296 |
| btc_intraday-00036 | 2026-12-18 06:00 | BUY | BTC | 41,740.3790 | €9.63 | €0.0289 |
| btc_intraday-00035 | 2026-12-17 03:00 | SELL | BTC | 41,866.6410 | €9.69 | €0.0291 |
| btc_intraday-00034 | 2026-12-16 12:00 | BUY | BTC | 41,039.5390 | €9.50 | €0.0285 |
| cash_secured_put-00002 | 2026-12-15 21:30 | SELL | SPY put 632.67 | 11.7089 | €0.18 | €0.0095 |
| cash_secured_put-00002 | 2026-12-15 21:30 | EXPIRE | SPY put 669.02 | 23.4368 | €0.35 | €0.0000 |
| covered_call-00002 | 2026-12-15 21:30 | SELL | SPY call 658.50 | 9.5364 | €0.14 | €0.0074 |
| covered_call-00002 | 2026-12-15 21:30 | EXPIRE | SPY call 696.33 | 0.0000 | €0.00 | €0.0000 |
| btc_intraday-00033 | 2026-12-15 17:00 | SELL | BTC | 41,778.7700 | €9.55 | €0.0287 |
| btc_intraday-00032 | 2026-12-15 05:00 | BUY | BTC | 41,664.9100 | €9.53 | €0.0286 |
| btc_intraday-00031 | 2026-12-14 15:00 | SELL | BTC | 43,391.3200 | €9.58 | €0.0288 |
| btc_intraday-00030 | 2026-12-14 08:00 | BUY | BTC | 43,951.0390 | €9.71 | €0.0291 |
| spy_rsi2-00004 | 2026-12-11 21:30 | BUY | SPY | 655.3582 | €10.07 | €0.0101 |
| btc_intraday-00029 | 2026-12-11 21:00 | SELL | BTC | 43,132.1800 | €9.77 | €0.0293 |
| btc_intraday-00028 | 2026-12-11 12:00 | BUY | BTC | 43,368.0310 | €9.82 | €0.0295 |

## How the live record is kept honest

- **Orders are written down before they can be filled.** Each run first fills earlier orders at the close of the first price bar that finished *after* the order was recorded, then records new orders. The order is committed to git before the price it fills at exists. See `results/live/orders.csv` and `fills.csv`.
- **Nothing live is recomputed from history.** Positions and cash are carried forward in `results/live/state.json`. If a run is missed, the order simply fills later, as it would for a real bot that was down.
- **Rule version `a1ef7b38b459`.** Every order, fill and daily value carries this hash of the rule code and the git commit that produced it. If the rule code changes at all, the hash changes, the current record is moved untouched to `results/archive/` and a new record starts from €10. This is enforced by the code, not by a promise.
- **This record started from commit [`da814c3`](https://github.com/abhinav279garg/paper-trading-lab/commit/da814c3bc112db9c2695dbc6b29c245439dd2e6c).**
- **Fills use the bar's closing price** plus the percentage cost below. A real order would not get exactly that price; the cost figure is the allowance for it.

Earlier records, kept unchanged: `results/archive/2026-11-12_v1-recomputed`.

## Backtest: what these rules would have done in the past

This is history, not evidence that the rules will work. Fees are included. "Hold" is simply buying the benchmark and doing nothing over the same period.

| # | Strategy | Period | Total | Per year | Worst drop | Sharpe | Hold: total | Hold: worst drop | Hold: Sharpe | Trades | Fees per €10 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Bitcoin trend following (50/200-day) | 2018-01-01 → 2026-12-19 | +162.0% | +11.3% | -64.0% | 0.47 | +286.9% BTC | -80.4% | 0.56 | 19 | €1.43 |
| 2 | Ether 20-day breakout | 2018-01-01 → 2026-12-19 | +2865.7% | +46.0% | -51.5% | 0.99 | +126.7% ETH | -93.5% | 0.53 | 127 | €62.24 |
| 3 | Bitcoin intraday mean reversion (hourly) | 2024-11-13 → 2026-12-20 | -90.6% | -67.5% | -91.2% | -4.39 | -46.9% BTC | -64.5% | -0.42 | 751 | €9.73 |
| 4 | S&P 500 ETF buy and hold (benchmark) | 2018-01-02 → 2026-12-18 | +247.1% | +14.9% | -33.1% | 0.79 | +247.1% SPY | -33.1% | 0.79 | 0 | €0.00 |
| 5 | ETF rotation, top 2 of 5, monthly | 2018-01-02 → 2026-12-18 | +66.5% | +5.9% | -34.0% | 0.40 | +247.1% SPY | -33.1% | 0.79 | 230 | €0.49 |
| 6 | Stock momentum, top 3 of 12, monthly | 2018-01-02 → 2026-12-18 | +462.0% | +21.3% | -29.9% | 0.90 | +247.1% SPY | -33.1% | 0.79 | 403 | €2.13 |
| 7 | Short-term mean reversion on S&P 500 ETF | 2018-01-02 → 2026-12-18 | +21.5% | +2.2% | -12.2% | 0.36 | +247.1% SPY | -33.1% | 0.79 | 132 | €1.44 |
| 8 | Futures trend, S&P / gold / oil, long-short | 2018-01-02 → 2026-12-18 | -38.6% | -5.3% | -47.2% | -0.22 | +247.1% SPY | -33.1% | 0.79 | 1083 | €1.05 |
| 9 | Covered call on S&P 500 ETF (model-priced) | 2018-01-02 → 2026-12-18 | +202.0% | +13.1% | -28.8% | 0.83 | +247.1% SPY | -33.1% | 0.79 | 216 | €1.05 |
| 10 | Cash-secured put on S&P 500 ETF (model-priced) | 2018-01-02 → 2026-12-18 | +118.6% | +9.1% | -24.2% | 0.74 | +247.1% SPY | -33.1% | 0.79 | 216 | €1.13 |

### All 9 daily strategies together, equal money in each

| Portfolio | Per year | Worst drop | Volatility | Sharpe |
|---|---|---|---|---|
| The strategies | +20.8% | -34.4% | 26.1% | 0.85 |
| The strategies without Ether breakout | +10.9% | -24.6% | 16.0% | 0.73 |
| Each strategy's own benchmark, held | +14.2% | -41.2% | 26.4% | 0.64 |
| Everything in the S&P 500 ETF | +14.9% | -33.1% | 20.2% | 0.79 |

The combined result leans almost entirely on one strategy. Without Ether breakout the rest did not beat simply holding the S&P 500 ETF on a risk-adjusted basis.

### Consistency check: the same backtest in two halves

This is **not** an out-of-sample test: both halves were already known when the rules were written. It only shows whether a result came from one lucky stretch. The only real out-of-sample evidence is the live record above.

| # | Strategy | Before 2022: strategy | hold | From 2022: strategy | hold | Beat hold in both? |
|---|---|---|---|---|---|---|
| 1 | Bitcoin trend following (50/200-day) | +153.8% | +258.0% | +0.3% | +4.9% | no |
| 2 | Ether 20-day breakout | +1957.9% | +403.2% | +44.1% | -56.0% | yes |
| 3 | Bitcoin intraday mean reversion (hourly) | n/a | n/a | n/a | n/a | history too short |
| 4 | S&P 500 ETF buy and hold (benchmark) | +100.9% | +100.9% | +72.5% | +72.5% | is the benchmark |
| 5 | ETF rotation, top 2 of 5, monthly | +14.0% | +100.9% | +47.8% | +72.5% | no |
| 6 | Stock momentum, top 3 of 12, monthly | +156.4% | +100.9% | +118.5% | +72.5% | yes |
| 7 | Short-term mean reversion on S&P 500 ETF | +10.9% | +100.9% | +9.6% | +72.5% | no |
| 8 | Futures trend, S&P / gold / oil, long-short | -19.7% | +100.9% | -23.4% | +72.5% | no |
| 9 | Covered call on S&P 500 ETF (model-priced) | +81.6% | +100.9% | +66.2% | +72.5% | no |
| 10 | Cash-secured put on S&P 500 ETF (model-priced) | +47.9% | +100.9% | +47.8% | +72.5% | no |

![Backtest charts](charts/backtest.png)

## Read this before believing any number above

- **Past results do not predict future results.** A rule that worked in a backtest often stops working.
- **Stock momentum still has some bias.** Its universe is the 12 largest US companies at the end of 2017, so it does not pick from today's winners. But 12 giants that all survived is a small and favourable sample.
- **Options are model-priced.** There is no free historical options data, so strategies 9 and 10 use a pricing formula with the VIX index as volatility, a 5% spread haircut and a rough adjustment for calls. Real covered-call funds have lagged the index over this period.
- **Futures and options cannot be traded at €10.** One futures contract needs thousands of euros of margin and one option contract covers 100 shares. The simulation allows fractions to show how the rule behaves.
- **Day trading loses to fees.** The hourly Bitcoin rule trades hundreds of times, and each trade pays the fee. GitHub's scheduler can also run late, which delays its orders.
- **Real fees at this size would be worse.** Costs are a percentage (0.30% crypto, 0.10% stocks/ETFs, 0.05% futures per trade). A flat €1 broker fee on a €10 order is 10%.
- **Currency:** US assets are converted to euros with the daily EUR/USD rate.
- **No taxes, no interest on cash.**

## How it works

- `lab/strategies.py`: the ten rules. `lab/engine.py`: trade arithmetic and backtest. `lab/live.py`: the forward paper engine. `lab/run.py`: the scheduled job. `tests/`: checks, run before every update.
- A decision made on one bar's closing price is executed on a later bar's closing price.
- Prices come from Yahoo Finance via the `yfinance` library.
- Run the backtest yourself: `pip install -r requirements.txt && python -m lab.run --offline` (outside GitHub Actions this never touches the live record).
