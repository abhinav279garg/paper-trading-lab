# Paper trading lab

**Simulated money only.** Ten rule-based strategies, each starting with an imaginary €10. No broker is connected and no real order is ever placed. This is an experiment, not investment advice.

_Last updated: 2026-12-26 16:15 UTC. Updated automatically by GitHub Actions._

## Live paper portfolio (record started 2026-11-13 03:54 UTC)

**Strategies: €100.00 → €96.12 (-3.9%)**  
**Just holding each benchmark: €100.00 → €93.58 (-6.4%)**

| # | Strategy | €10 is now | Hold instead | Holding now | Waiting order | Fills |
|---|---|---|---|---|---|---|
| 1 | Bitcoin trend following (50/200-day) | €7.02 (-29.8%) | €7.13 BTC | cash |  | 2 |
| 2 | Ether 20-day breakout | €10.00 (+0.0%) | €8.05 ETH | cash | yes | 0 |
| 3 | Bitcoin intraday mean reversion (hourly) | €9.38 (-6.2%) | €7.27 BTC | BTC +100% | yes | 38 |
| 4 | S&P 500 ETF buy and hold (benchmark) | €10.15 (+1.5%) | €10.16 SPY | SPY +100% |  | 1 |
| 5 | ETF rotation, top 2 of 5, monthly | €10.07 (+0.7%) | €10.16 SPY | EFA +50%, SPY +50% |  | 2 |
| 6 | Stock momentum, top 3 of 12, monthly | €9.64 (-3.6%) | €10.16 SPY | BRK +34%, JNJ +32%, WMT +33% |  | 2 |
| 7 | Short-term mean reversion on S&P 500 ETF | €10.40 (+4.0%) | €10.16 SPY | cash |  | 4 |
| 8 | Futures trend, S&P / gold / oil, long-short | €9.62 (-3.8%) | €10.16 SPY | BZ -35%, ES +34%, GC -34% |  | 17 |
| 9 | Covered call on S&P 500 ETF (model-priced) | €9.88 (-1.2%) | €10.16 SPY | shares + short call, strike 658.50, 13 trading days left |  | 2 |
| 10 | Cash-secured put on S&P 500 ETF (model-priced) | €9.96 (-0.4%) | €10.16 SPY | cash + short put, strike 632.67, 13 trading days left |  | 2 |

Risk-adjusted comparison (Sharpe, worst drop) appears once 30 daily values are recorded (28 so far).

Each strategy started in cash. "Hold instead" is €10 put into that strategy's benchmark at the same moment. Judge a strategy by its number of fills and its result against that benchmark, not by elapsed time alone: a monthly rule produces about 12 decisions a year.

### Orders waiting to be filled

Recorded now, filled at the close of the next finished price bar.

| Order | Recorded (UTC) | Instruction |
|---|---|---|
| btc_intraday-00043 | 2026-12-26 16:15 | all cash |
| eth_breakout-00002 | 2026-12-26 02:22 | ETH +100% |

### Latest fills

| Order | Bar closed (UTC) | Action | Asset | Price | Value | Fee |
|---|---|---|---|---|---|---|
| btc_intraday-00042 | 2026-12-26 07:00 | BUY | BTC | 45,750.6210 | €9.31 | €0.0279 |
| futures_trend-00017 | 2026-12-24 21:30 | SELL | BZ | 82.6448 | €6.47 | €0.0032 |
| futures_trend-00017 | 2026-12-24 21:30 | BUY | GC | 3,416.2404 | €0.01 | €0.0000 |
| futures_trend-00017 | 2026-12-24 21:30 | SELL | ES | 7,020.6378 | €0.03 | €0.0000 |
| futures_trend-00016 | 2026-12-23 21:30 | BUY | BZ | 82.5656 | €6.45 | €0.0032 |
| futures_trend-00016 | 2026-12-23 21:30 | SELL | GC | 3,400.2616 | €0.01 | €0.0000 |
| futures_trend-00016 | 2026-12-23 21:30 | BUY | ES | 6,955.5265 | €0.00 | €0.0000 |
| futures_trend-00015 | 2026-12-21 21:30 | BUY | BZ | 82.8512 | €0.01 | €0.0000 |
| futures_trend-00015 | 2026-12-21 21:30 | SELL | GC | 3,401.6816 | €0.06 | €0.0000 |
| futures_trend-00015 | 2026-12-21 21:30 | BUY | ES | 6,950.9204 | €6.48 | €0.0032 |
| btc_intraday-00041 | 2026-12-21 15:00 | SELL | BTC | 41,996.1990 | €9.37 | €0.0281 |
| futures_trend-00014 | 2026-12-20 21:30 | BUY | BZ | 82.5671 | €0.03 | €0.0000 |
| futures_trend-00014 | 2026-12-20 21:30 | BUY | GC | 3,461.0878 | €0.05 | €0.0000 |
| futures_trend-00014 | 2026-12-20 21:30 | SELL | ES | 6,902.3048 | €6.47 | €0.0032 |
| btc_intraday-00040 | 2026-12-21 00:00 | BUY | BTC | 43,466.3200 | €9.70 | €0.0291 |
| btc_intraday-00039 | 2026-12-20 15:00 | SELL | BTC | 43,277.0000 | €9.75 | €0.0293 |
| btc_intraday-00038 | 2026-12-20 06:00 | BUY | BTC | 43,551.6410 | €9.82 | €0.0294 |
| spy_rsi2-00005 | 2026-12-18 21:30 | SELL | SPY | 677.8588 | €10.41 | €0.0104 |
| futures_trend-00013 | 2026-12-18 21:30 | SELL | BZ | 82.2220 | €0.05 | €0.0000 |
| futures_trend-00013 | 2026-12-18 21:30 | SELL | GC | 3,424.8465 | €0.07 | €0.0000 |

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
| 1 | Bitcoin trend following (50/200-day) | 2018-01-01 → 2026-12-25 | +162.0% | +11.3% | -64.0% | 0.47 | +308.0% BTC | -80.4% | 0.57 | 19 | €1.43 |
| 2 | Ether 20-day breakout | 2018-01-01 → 2026-12-25 | +2865.7% | +45.9% | -51.5% | 0.99 | +128.3% ETH | -93.5% | 0.53 | 127 | €62.24 |
| 3 | Bitcoin intraday mean reversion (hourly) | 2024-11-13 → 2026-12-26 | -91.1% | -68.2% | -91.3% | -4.47 | -44.5% BTC | -64.5% | -0.36 | 756 | €9.75 |
| 4 | S&P 500 ETF buy and hold (benchmark) | 2018-01-02 → 2026-12-24 | +255.0% | +15.2% | -33.1% | 0.80 | +255.0% SPY | -33.1% | 0.80 | 0 | €0.00 |
| 5 | ETF rotation, top 2 of 5, monthly | 2018-01-02 → 2026-12-24 | +71.3% | +6.2% | -34.0% | 0.41 | +255.0% SPY | -33.1% | 0.80 | 230 | €0.49 |
| 6 | Stock momentum, top 3 of 12, monthly | 2018-01-02 → 2026-12-24 | +476.0% | +21.5% | -29.9% | 0.91 | +255.0% SPY | -33.1% | 0.80 | 403 | €2.13 |
| 7 | Short-term mean reversion on S&P 500 ETF | 2018-01-02 → 2026-12-24 | +21.5% | +2.2% | -12.2% | 0.36 | +255.0% SPY | -33.1% | 0.80 | 132 | €1.44 |
| 8 | Futures trend, S&P / gold / oil, long-short | 2018-01-02 → 2026-12-24 | -38.2% | -5.2% | -47.2% | -0.22 | +255.0% SPY | -33.1% | 0.80 | 1092 | €1.06 |
| 9 | Covered call on S&P 500 ETF (model-priced) | 2018-01-02 → 2026-12-24 | +204.1% | +13.2% | -28.8% | 0.83 | +255.0% SPY | -33.1% | 0.80 | 216 | €1.05 |
| 10 | Cash-secured put on S&P 500 ETF (model-priced) | 2018-01-02 → 2026-12-24 | +119.0% | +9.1% | -24.2% | 0.74 | +255.0% SPY | -33.1% | 0.80 | 216 | €1.13 |

### All 9 daily strategies together, equal money in each

| Portfolio | Per year | Worst drop | Volatility | Sharpe |
|---|---|---|---|---|
| The strategies | +20.8% | -34.4% | 26.1% | 0.85 |
| The strategies without Ether breakout | +11.0% | -24.6% | 15.9% | 0.74 |
| Each strategy's own benchmark, held | +14.5% | -41.2% | 26.4% | 0.65 |
| Everything in the S&P 500 ETF | +15.2% | -33.1% | 20.2% | 0.80 |

The combined result leans almost entirely on one strategy. Without Ether breakout the rest did not beat simply holding the S&P 500 ETF on a risk-adjusted basis.

### Consistency check: the same backtest in two halves

This is **not** an out-of-sample test: both halves were already known when the rules were written. It only shows whether a result came from one lucky stretch. The only real out-of-sample evidence is the live record above.

| # | Strategy | Before 2022: strategy | hold | From 2022: strategy | hold | Beat hold in both? |
|---|---|---|---|---|---|---|
| 1 | Bitcoin trend following (50/200-day) | +153.8% | +258.0% | +0.3% | +10.7% | no |
| 2 | Ether 20-day breakout | +1957.9% | +403.2% | +44.1% | -55.7% | yes |
| 3 | Bitcoin intraday mean reversion (hourly) | n/a | n/a | n/a | n/a | history too short |
| 4 | S&P 500 ETF buy and hold (benchmark) | +100.9% | +100.9% | +76.5% | +76.5% | is the benchmark |
| 5 | ETF rotation, top 2 of 5, monthly | +14.0% | +100.9% | +52.1% | +76.5% | no |
| 6 | Stock momentum, top 3 of 12, monthly | +156.4% | +100.9% | +123.9% | +76.5% | yes |
| 7 | Short-term mean reversion on S&P 500 ETF | +10.9% | +100.9% | +9.6% | +76.5% | no |
| 8 | Futures trend, S&P / gold / oil, long-short | -19.7% | +100.9% | -22.9% | +76.5% | no |
| 9 | Covered call on S&P 500 ETF (model-priced) | +81.6% | +100.9% | +67.4% | +76.5% | no |
| 10 | Cash-secured put on S&P 500 ETF (model-priced) | +47.9% | +100.9% | +48.0% | +76.5% | no |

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
