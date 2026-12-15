# Paper trading lab

**Simulated money only.** Ten rule-based strategies, each starting with an imaginary €10. No broker is connected and no real order is ever placed. This is an experiment, not investment advice.

_Last updated: 2026-12-15 16:03 UTC. Updated automatically by GitHub Actions._

## Live paper portfolio (record started 2026-11-13 03:54 UTC)

**Strategies: €100.00 → €94.28 (-5.7%)**  
**Just holding each benchmark: €100.00 → €86.53 (-13.5%)**

| # | Strategy | €10 is now | Hold instead | Holding now | Waiting order | Fills |
|---|---|---|---|---|---|---|
| 1 | Bitcoin trend following (50/200-day) | €7.02 (-29.8%) | €6.54 BTC | cash |  | 2 |
| 2 | Ether 20-day breakout | €10.00 (+0.0%) | €7.05 ETH | cash |  | 0 |
| 3 | Bitcoin intraday mean reversion (hourly) | €9.58 (-4.2%) | €6.60 BTC | BTC +100% | yes | 28 |
| 4 | S&P 500 ETF buy and hold (benchmark) | €9.46 (-5.4%) | €9.48 SPY | SPY +100% |  | 1 |
| 5 | ETF rotation, top 2 of 5, monthly | €9.52 (-4.8%) | €9.48 SPY | EFA +50%, SPY +50% |  | 2 |
| 6 | Stock momentum, top 3 of 12, monthly | €9.37 (-6.3%) | €9.48 SPY | BRK +33%, JNJ +33%, WMT +33% |  | 2 |
| 7 | Short-term mean reversion on S&P 500 ETF | €9.94 (-0.6%) | €9.48 SPY | SPY +100% |  | 3 |
| 8 | Futures trend, S&P / gold / oil, long-short | €10.04 (+0.4%) | €9.48 SPY | BZ -30%, ES -31%, GC -32% |  | 12 |
| 9 | Covered call on S&P 500 ETF (model-priced) | €9.56 (-4.4%) | €9.48 SPY | shares + short call, strike 696.33, 0 trading days left | yes | 1 |
| 10 | Cash-secured put on S&P 500 ETF (model-priced) | €9.80 (-2.0%) | €9.48 SPY | cash + short put, strike 669.02, 0 trading days left | yes | 1 |

Risk-adjusted comparison (Sharpe, worst drop) appears once 30 daily values are recorded (21 so far).

Each strategy started in cash. "Hold instead" is €10 put into that strategy's benchmark at the same moment. Judge a strategy by its number of fills and its result against that benchmark, not by elapsed time alone: a monthly rule produces about 12 decisions a year.

### Orders waiting to be filled

Recorded now, filled at the close of the next finished price bar.

| Order | Recorded (UTC) | Instruction |
|---|---|---|
| btc_intraday-00033 | 2026-12-15 16:02 | all cash |
| cash_secured_put-00002 | 2026-12-15 16:02 | settle and sell next 21-day put, 2% out of the money |
| covered_call-00002 | 2026-12-15 16:02 | settle and sell next 21-day call, 2% out of the money |

### Latest fills

| Order | Bar closed (UTC) | Action | Asset | Price | Value | Fee |
|---|---|---|---|---|---|---|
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
| futures_trend-00011 | 2026-12-04 21:30 | BUY | GC | 3,532.8444 | €0.10 | €0.0001 |
| futures_trend-00011 | 2026-12-04 21:30 | SELL | ES | 6,751.3017 | €0.00 | €0.0000 |
| btc_intraday-00025 | 2026-12-05 00:00 | BUY | BTC | 42,030.9490 | €10.00 | €0.0300 |
| btc_intraday-00024 | 2026-12-04 02:00 | SELL | BTC | 48,497.9220 | €10.06 | €0.0302 |
| futures_trend-00010 | 2026-12-03 21:30 | SELL | BZ | 83.2517 | €6.48 | €0.0032 |
| futures_trend-00010 | 2026-12-03 21:30 | BUY | GC | 3,477.9394 | €0.24 | €0.0001 |
| futures_trend-00010 | 2026-12-03 21:30 | SELL | ES | 6,858.0063 | €0.11 | €0.0001 |
| btc_intraday-00023 | 2026-12-03 12:00 | BUY | BTC | 48,395.9690 | €10.04 | €0.0301 |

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
| 1 | Bitcoin trend following (50/200-day) | 2018-01-01 → 2026-12-14 | +162.0% | +11.4% | -64.0% | 0.47 | +274.0% BTC | -80.4% | 0.55 | 19 | €1.43 |
| 2 | Ether 20-day breakout | 2018-01-01 → 2026-12-14 | +2865.7% | +46.0% | -51.5% | 0.99 | +100.2% ETH | -93.5% | 0.51 | 127 | €62.24 |
| 3 | Bitcoin intraday mean reversion (hourly) | 2024-11-13 → 2026-12-15 | -90.8% | -68.1% | -91.2% | -4.48 | -49.6% BTC | -64.5% | -0.48 | 746 | €9.72 |
| 4 | S&P 500 ETF buy and hold (benchmark) | 2018-01-02 → 2026-12-14 | +230.0% | +14.3% | -33.1% | 0.76 | +230.0% SPY | -33.1% | 0.76 | 0 | €0.00 |
| 5 | ETF rotation, top 2 of 5, monthly | 2018-01-02 → 2026-12-14 | +61.3% | +5.5% | -34.0% | 0.38 | +230.0% SPY | -33.1% | 0.76 | 230 | €0.49 |
| 6 | Stock momentum, top 3 of 12, monthly | 2018-01-02 → 2026-12-14 | +459.4% | +21.2% | -29.9% | 0.90 | +230.0% SPY | -33.1% | 0.76 | 403 | €2.13 |
| 7 | Short-term mean reversion on S&P 500 ETF | 2018-01-02 → 2026-12-14 | +15.7% | +1.6% | -12.2% | 0.28 | +230.0% SPY | -33.1% | 0.76 | 131 | €1.43 |
| 8 | Futures trend, S&P / gold / oil, long-short | 2018-01-02 → 2026-12-14 | -36.6% | -5.0% | -47.2% | -0.20 | +230.0% SPY | -33.1% | 0.76 | 1080 | €1.05 |
| 9 | Covered call on S&P 500 ETF (model-priced) | 2018-01-02 → 2026-12-14 | +191.4% | +12.7% | -28.8% | 0.81 | +230.0% SPY | -33.1% | 0.76 | 216 | €1.05 |
| 10 | Cash-secured put on S&P 500 ETF (model-priced) | 2018-01-02 → 2026-12-14 | +113.7% | +8.9% | -24.2% | 0.73 | +230.0% SPY | -33.1% | 0.76 | 216 | €1.13 |

### All 9 daily strategies together, equal money in each

| Portfolio | Per year | Worst drop | Volatility | Sharpe |
|---|---|---|---|---|
| The strategies | +20.7% | -34.4% | 26.2% | 0.85 |
| The strategies without Ether breakout | +10.6% | -24.6% | 16.0% | 0.71 |
| Each strategy's own benchmark, held | +13.6% | -41.2% | 26.4% | 0.61 |
| Everything in the S&P 500 ETF | +14.3% | -33.1% | 20.2% | 0.76 |

The combined result leans almost entirely on one strategy. Without Ether breakout the rest did not beat simply holding the S&P 500 ETF on a risk-adjusted basis.

### Consistency check: the same backtest in two halves

This is **not** an out-of-sample test: both halves were already known when the rules were written. It only shows whether a result came from one lucky stretch. The only real out-of-sample evidence is the live record above.

| # | Strategy | Before 2022: strategy | hold | From 2022: strategy | hold | Beat hold in both? |
|---|---|---|---|---|---|---|
| 1 | Bitcoin trend following (50/200-day) | +153.8% | +258.0% | +0.3% | +1.5% | no |
| 2 | Ether 20-day breakout | +1957.9% | +403.2% | +44.1% | -61.1% | yes |
| 3 | Bitcoin intraday mean reversion (hourly) | n/a | n/a | n/a | n/a | history too short |
| 4 | S&P 500 ETF buy and hold (benchmark) | +100.9% | +100.9% | +64.0% | +64.0% | is the benchmark |
| 5 | ETF rotation, top 2 of 5, monthly | +14.0% | +100.9% | +43.2% | +64.0% | no |
| 6 | Stock momentum, top 3 of 12, monthly | +156.4% | +100.9% | +117.5% | +64.0% | yes |
| 7 | Short-term mean reversion on S&P 500 ETF | +10.9% | +100.9% | +4.3% | +64.0% | no |
| 8 | Futures trend, S&P / gold / oil, long-short | -19.7% | +100.9% | -20.9% | +64.0% | no |
| 9 | Covered call on S&P 500 ETF (model-priced) | +81.6% | +100.9% | +60.4% | +64.0% | no |
| 10 | Cash-secured put on S&P 500 ETF (model-priced) | +47.9% | +100.9% | +44.5% | +64.0% | no |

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
