# Paper trading lab

**Simulated money only.** Ten rule-based strategies, each starting with an imaginary €10. No broker is connected and no real order is ever placed. This is an experiment, not investment advice.

_Last updated: 2026-12-18 19:40 UTC. Updated automatically by GitHub Actions._

## Live paper portfolio (record started 2026-11-13 03:54 UTC)

**Strategies: €100.00 → €95.44 (-4.6%)**  
**Just holding each benchmark: €100.00 → €89.56 (-10.4%)**

| # | Strategy | €10 is now | Hold instead | Holding now | Waiting order | Fills |
|---|---|---|---|---|---|---|
| 1 | Bitcoin trend following (50/200-day) | €7.02 (-29.8%) | €6.48 BTC | cash |  | 2 |
| 2 | Ether 20-day breakout | €10.00 (+0.0%) | €7.20 ETH | cash |  | 0 |
| 3 | Bitcoin intraday mean reversion (hourly) | €9.88 (-1.2%) | €6.75 BTC | BTC +100% | yes | 32 |
| 4 | S&P 500 ETF buy and hold (benchmark) | €9.86 (-1.4%) | €9.88 SPY | SPY +100% |  | 1 |
| 5 | ETF rotation, top 2 of 5, monthly | €9.76 (-2.4%) | €9.88 SPY | EFA +50%, SPY +50% |  | 2 |
| 6 | Stock momentum, top 3 of 12, monthly | €9.22 (-7.8%) | €9.88 SPY | BRK +34%, JNJ +33%, WMT +33% |  | 2 |
| 7 | Short-term mean reversion on S&P 500 ETF | €10.35 (+3.5%) | €9.88 SPY | SPY +100% | yes | 3 |
| 8 | Futures trend, S&P / gold / oil, long-short | €9.63 (-3.7%) | €9.88 SPY | BZ -34%, ES -34%, GC -34% | yes | 12 |
| 9 | Covered call on S&P 500 ETF (model-priced) | €9.79 (-2.1%) | €9.88 SPY | shares + short call, strike 658.50, 18 trading days left |  | 2 |
| 10 | Cash-secured put on S&P 500 ETF (model-priced) | €9.92 (-0.8%) | €9.88 SPY | cash + short put, strike 632.67, 18 trading days left |  | 2 |

Risk-adjusted comparison (Sharpe, worst drop) appears once 30 daily values are recorded (23 so far).

Each strategy started in cash. "Hold instead" is €10 put into that strategy's benchmark at the same moment. Judge a strategy by its number of fills and its result against that benchmark, not by elapsed time alone: a monthly rule produces about 12 decisions a year.

### Orders waiting to be filled

Recorded now, filled at the close of the next finished price bar.

| Order | Recorded (UTC) | Instruction |
|---|---|---|
| btc_intraday-00037 | 2026-12-18 19:40 | all cash |
| futures_trend-00013 | 2026-12-18 01:30 | BZ -33%, ES +33%, GC -33% |
| spy_rsi2-00005 | 2026-12-18 05:49 | all cash |

### Latest fills

| Order | Bar closed (UTC) | Action | Asset | Price | Value | Fee |
|---|---|---|---|---|---|---|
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
| futures_trend-00012 | 2026-12-08 21:30 | SELL | BZ | 83.4751 | €0.05 | €0.0000 |
| futures_trend-00012 | 2026-12-08 21:30 | SELL | GC | 3,492.7103 | €0.05 | €0.0000 |
| futures_trend-00012 | 2026-12-08 21:30 | SELL | ES | 6,679.3911 | €6.41 | €0.0032 |
| btc_trend-00002 | 2026-12-09 00:00 | SELL | BTC | 44,012.4000 | €7.04 | €0.0211 |
| btc_intraday-00026 | 2026-12-05 08:00 | SELL | BTC | 41,514.0120 | €9.88 | €0.0296 |
| futures_trend-00011 | 2026-12-04 21:30 | BUY | BZ | 84.5641 | €0.10 | €0.0001 |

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
| 1 | Bitcoin trend following (50/200-day) | 2018-01-01 → 2026-12-17 | +162.0% | +11.4% | -64.0% | 0.47 | +270.7% BTC | -80.4% | 0.55 | 19 | €1.43 |
| 2 | Ether 20-day breakout | 2018-01-01 → 2026-12-17 | +2865.7% | +46.0% | -51.5% | 0.99 | +104.2% ETH | -93.5% | 0.51 | 127 | €62.24 |
| 3 | Bitcoin intraday mean reversion (hourly) | 2024-11-13 → 2026-12-18 | -90.7% | -67.8% | -91.2% | -4.42 | -48.4% BTC | -64.5% | -0.45 | 750 | €9.73 |
| 4 | S&P 500 ETF buy and hold (benchmark) | 2018-01-02 → 2026-12-17 | +243.9% | +14.8% | -33.1% | 0.79 | +243.9% SPY | -33.1% | 0.79 | 0 | €0.00 |
| 5 | ETF rotation, top 2 of 5, monthly | 2018-01-02 → 2026-12-17 | +65.9% | +5.8% | -34.0% | 0.40 | +243.9% SPY | -33.1% | 0.79 | 230 | €0.49 |
| 6 | Stock momentum, top 3 of 12, monthly | 2018-01-02 → 2026-12-16 | +450.4% | +21.0% | -29.9% | 0.89 | +230.2% SPY | -33.1% | 0.76 | 403 | €2.13 |
| 7 | Short-term mean reversion on S&P 500 ETF | 2018-01-02 → 2026-12-17 | +20.5% | +2.1% | -12.2% | 0.35 | +243.9% SPY | -33.1% | 0.79 | 131 | €1.43 |
| 8 | Futures trend, S&P / gold / oil, long-short | 2018-01-02 → 2026-12-17 | -39.2% | -5.4% | -47.2% | -0.23 | +243.9% SPY | -33.1% | 0.79 | 1080 | €1.05 |
| 9 | Covered call on S&P 500 ETF (model-priced) | 2018-01-02 → 2026-12-17 | +200.0% | +13.1% | -28.8% | 0.83 | +243.9% SPY | -33.1% | 0.79 | 216 | €1.05 |
| 10 | Cash-secured put on S&P 500 ETF (model-priced) | 2018-01-02 → 2026-12-17 | +117.9% | +9.1% | -24.2% | 0.74 | +243.9% SPY | -33.1% | 0.79 | 216 | €1.13 |

### All 9 daily strategies together, equal money in each

| Portfolio | Per year | Worst drop | Volatility | Sharpe |
|---|---|---|---|---|
| The strategies | +20.7% | -34.4% | 26.1% | 0.85 |
| The strategies without Ether breakout | +10.8% | -24.6% | 16.0% | 0.72 |
| Each strategy's own benchmark, held | +13.9% | -41.2% | 26.4% | 0.63 |
| Everything in the S&P 500 ETF | +14.8% | -33.1% | 20.2% | 0.78 |

The combined result leans almost entirely on one strategy. Without Ether breakout the rest did not beat simply holding the S&P 500 ETF on a risk-adjusted basis.

### Consistency check: the same backtest in two halves

This is **not** an out-of-sample test: both halves were already known when the rules were written. It only shows whether a result came from one lucky stretch. The only real out-of-sample evidence is the live record above.

| # | Strategy | Before 2022: strategy | hold | From 2022: strategy | hold | Beat hold in both? |
|---|---|---|---|---|---|---|
| 1 | Bitcoin trend following (50/200-day) | +153.8% | +258.0% | +0.3% | +0.5% | no |
| 2 | Ether 20-day breakout | +1957.9% | +403.2% | +44.1% | -60.4% | yes |
| 3 | Bitcoin intraday mean reversion (hourly) | n/a | n/a | n/a | n/a | history too short |
| 4 | S&P 500 ETF buy and hold (benchmark) | +100.9% | +100.9% | +70.9% | +70.9% | is the benchmark |
| 5 | ETF rotation, top 2 of 5, monthly | +14.0% | +100.9% | +47.2% | +70.9% | no |
| 6 | Stock momentum, top 3 of 12, monthly | +156.4% | +100.9% | +114.0% | +64.1% | yes |
| 7 | Short-term mean reversion on S&P 500 ETF | +10.9% | +100.9% | +8.7% | +70.9% | no |
| 8 | Futures trend, S&P / gold / oil, long-short | -19.7% | +100.9% | -24.1% | +70.9% | no |
| 9 | Covered call on S&P 500 ETF (model-priced) | +81.6% | +100.9% | +65.2% | +70.9% | no |
| 10 | Cash-secured put on S&P 500 ETF (model-priced) | +47.9% | +100.9% | +47.3% | +70.9% | no |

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
