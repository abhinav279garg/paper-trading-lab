# Paper trading lab

**Simulated money only.** Ten rule-based strategies, each starting with an imaginary €10. No broker is connected and no real order is ever placed. This is an experiment, not investment advice.

_Last updated: 2026-12-02 17:29 UTC. Updated automatically by GitHub Actions._

## Live paper portfolio (record started 2026-11-13 03:54 UTC)

**Strategies: €100.00 → €98.42 (-1.6%)**  
**Just holding each benchmark: €100.00 → €95.17 (-4.8%)**

| # | Strategy | €10 is now | Hold instead | Holding now | Waiting order | Fills |
|---|---|---|---|---|---|---|
| 1 | Bitcoin trend following (50/200-day) | €8.78 (-12.2%) | €8.44 BTC | BTC +100% |  | 1 |
| 2 | Ether 20-day breakout | €10.00 (+0.0%) | €8.38 ETH | cash |  | 0 |
| 3 | Bitcoin intraday mean reversion (hourly) | €10.07 (+0.7%) | €8.68 BTC | cash |  | 19 |
| 4 | S&P 500 ETF buy and hold (benchmark) | €9.94 (-0.6%) | €9.95 SPY | SPY +100% |  | 1 |
| 5 | ETF rotation, top 2 of 5, monthly | €9.89 (-1.1%) | €9.95 SPY | EFA +50%, SPY +50% | yes | 1 |
| 6 | Stock momentum, top 3 of 12, monthly | €9.55 (-4.5%) | €9.95 SPY | AAPL +35%, JNJ +33%, MSFT +32% | yes | 1 |
| 7 | Short-term mean reversion on S&P 500 ETF | €10.08 (+0.8%) | €9.95 SPY | cash |  | 2 |
| 8 | Futures trend, S&P / gold / oil, long-short | €10.08 (+0.8%) | €9.95 SPY | ES +33%, GC -33%, BZ +33% |  | 9 |
| 9 | Covered call on S&P 500 ETF (model-priced) | €10.00 (-0.0%) | €9.95 SPY | shares + short call, strike 696.33, 9 trading days left |  | 1 |
| 10 | Cash-secured put on S&P 500 ETF (model-priced) | €10.04 (+0.4%) | €9.95 SPY | cash + short put, strike 669.02, 9 trading days left |  | 1 |

Risk-adjusted comparison (Sharpe, worst drop) appears once 30 daily values are recorded (12 so far).

Each strategy started in cash. "Hold instead" is €10 put into that strategy's benchmark at the same moment. Judge a strategy by its number of fills and its result against that benchmark, not by elapsed time alone: a monthly rule produces about 12 decisions a year.

### Orders waiting to be filled

Recorded now, filled at the close of the next finished price bar.

| Order | Recorded (UTC) | Instruction |
|---|---|---|
| etf_rotation-00002 | 2026-12-02 17:29 | SPY +50%, EFA +50% |
| stock_momentum-00002 | 2026-12-02 17:29 | BRK +33%, JNJ +33%, WMT +33% |

### Latest fills

| Order | Bar closed (UTC) | Action | Asset | Price | Value | Fee |
|---|---|---|---|---|---|---|
| futures_trend-00009 | 2026-12-01 21:30 | BUY | BZ | 87.0999 | €6.71 | €0.0034 |
| futures_trend-00009 | 2026-12-01 21:30 | SELL | GC | 3,333.3946 | €0.01 | €0.0000 |
| futures_trend-00009 | 2026-12-01 21:30 | BUY | ES | 6,813.6710 | €6.77 | €0.0034 |
| btc_intraday-00022 | 2026-12-01 11:00 | SELL | BTC | 56,074.5200 | €10.10 | €0.0303 |
| futures_trend-00008 | 2026-11-30 21:30 | SELL | BZ | 87.4942 | €6.84 | €0.0034 |
| futures_trend-00008 | 2026-11-30 21:30 | SELL | GC | 3,352.8761 | €0.08 | €0.0000 |
| futures_trend-00008 | 2026-11-30 21:30 | SELL | ES | 6,723.4961 | €0.05 | €0.0000 |
| btc_intraday-00021 | 2026-11-30 22:00 | BUY | BTC | 54,152.0120 | €9.76 | €0.0293 |
| futures_trend-00007 | 2026-11-29 21:30 | BUY | BZ | 83.3933 | €6.67 | €0.0033 |
| futures_trend-00007 | 2026-11-29 21:30 | BUY | GC | 3,373.9211 | €0.06 | €0.0000 |
| futures_trend-00007 | 2026-11-29 21:30 | BUY | ES | 6,703.1380 | €0.05 | €0.0000 |
| btc_intraday-00019 | 2026-11-28 04:00 | SELL | BTC | 54,842.7190 | €9.81 | €0.0294 |
| futures_trend-00006 | 2026-11-27 21:30 | SELL | BZ | 82.7918 | €6.64 | €0.0033 |
| futures_trend-00006 | 2026-11-27 21:30 | BUY | GC | 3,343.4803 | €0.03 | €0.0000 |
| futures_trend-00006 | 2026-11-27 21:30 | BUY | ES | 6,660.7577 | €0.02 | €0.0000 |
| btc_intraday-00018 | 2026-11-27 19:00 | BUY | BTC | 54,729.0120 | €9.79 | €0.0294 |
| futures_trend-00005 | 2026-11-26 21:30 | BUY | BZ | 84.1287 | €6.91 | €0.0035 |
| futures_trend-00005 | 2026-11-26 21:30 | BUY | GC | 3,331.7837 | €0.23 | €0.0001 |
| futures_trend-00005 | 2026-11-26 21:30 | BUY | ES | 6,666.5299 | €0.18 | €0.0001 |
| btc_intraday-00017 | 2026-11-25 23:00 | SELL | BTC | 54,698.8520 | €9.85 | €0.0296 |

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
| 1 | Bitcoin trend following (50/200-day) | 2018-01-01 → 2026-12-01 | +231.5% | +14.4% | -63.3% | 0.52 | +382.8% BTC | -80.4% | 0.60 | 18 | €1.35 |
| 2 | Ether 20-day breakout | 2018-01-01 → 2026-12-01 | +2865.7% | +46.3% | -51.5% | 0.99 | +137.9% ETH | -93.5% | 0.53 | 127 | €62.24 |
| 3 | Bitcoin intraday mean reversion (hourly) | 2024-11-13 → 2026-12-02 | -88.6% | -65.4% | -89.8% | -4.39 | -33.7% BTC | -52.8% | -0.22 | 732 | €9.68 |
| 4 | S&P 500 ETF buy and hold (benchmark) | 2018-01-02 → 2026-12-01 | +246.6% | +15.0% | -33.1% | 0.79 | +246.6% SPY | -33.1% | 0.79 | 0 | €0.00 |
| 5 | ETF rotation, top 2 of 5, monthly | 2018-01-02 → 2026-12-01 | +67.4% | +6.0% | -34.0% | 0.40 | +246.6% SPY | -33.1% | 0.79 | 228 | €0.49 |
| 6 | Stock momentum, top 3 of 12, monthly | 2018-01-02 → 2026-12-01 | +469.8% | +21.6% | -29.9% | 0.91 | +246.6% SPY | -33.1% | 0.79 | 398 | €2.05 |
| 7 | Short-term mean reversion on S&P 500 ETF | 2018-01-02 → 2026-12-01 | +17.3% | +1.8% | -12.2% | 0.31 | +246.6% SPY | -33.1% | 0.79 | 130 | €1.42 |
| 8 | Futures trend, S&P / gold / oil, long-short | 2018-01-02 → 2026-12-01 | -37.1% | -5.1% | -47.2% | -0.21 | +246.6% SPY | -33.1% | 0.79 | 1074 | €1.04 |
| 9 | Covered call on S&P 500 ETF (model-priced) | 2018-01-02 → 2026-12-01 | +203.8% | +13.3% | -28.8% | 0.84 | +246.6% SPY | -33.1% | 0.79 | 214 | €1.03 |
| 10 | Cash-secured put on S&P 500 ETF (model-priced) | 2018-01-02 → 2026-12-01 | +117.6% | +9.1% | -24.2% | 0.74 | +246.6% SPY | -33.1% | 0.79 | 214 | €1.11 |

### All 9 daily strategies together, equal money in each

| Portfolio | Per year | Worst drop | Volatility | Sharpe |
|---|---|---|---|---|
| The strategies | +21.1% | -34.4% | 26.2% | 0.86 |
| The strategies without Ether breakout | +11.4% | -24.6% | 15.9% | 0.76 |
| Each strategy's own benchmark, held | +14.8% | -41.2% | 26.4% | 0.65 |
| Everything in the S&P 500 ETF | +15.0% | -33.1% | 20.2% | 0.79 |

The combined result leans almost entirely on one strategy. Without Ether breakout the rest did not beat simply holding the S&P 500 ETF on a risk-adjusted basis.

### Consistency check: the same backtest in two halves

This is **not** an out-of-sample test: both halves were already known when the rules were written. It only shows whether a result came from one lucky stretch. The only real out-of-sample evidence is the live record above.

| # | Strategy | Before 2022: strategy | hold | From 2022: strategy | hold | Beat hold in both? |
|---|---|---|---|---|---|---|
| 1 | Bitcoin trend following (50/200-day) | +153.8% | +258.0% | +26.8% | +31.0% | no |
| 2 | Ether 20-day breakout | +1957.9% | +403.2% | +44.1% | -53.8% | yes |
| 3 | Bitcoin intraday mean reversion (hourly) | n/a | n/a | n/a | n/a | history too short |
| 4 | S&P 500 ETF buy and hold (benchmark) | +100.9% | +100.9% | +72.3% | +72.3% | is the benchmark |
| 5 | ETF rotation, top 2 of 5, monthly | +14.0% | +100.9% | +48.6% | +72.3% | no |
| 6 | Stock momentum, top 3 of 12, monthly | +156.4% | +100.9% | +121.5% | +72.3% | yes |
| 7 | Short-term mean reversion on S&P 500 ETF | +10.9% | +100.9% | +5.8% | +72.3% | no |
| 8 | Futures trend, S&P / gold / oil, long-short | -19.7% | +100.9% | -21.5% | +72.3% | no |
| 9 | Covered call on S&P 500 ETF (model-priced) | +81.6% | +100.9% | +67.2% | +72.3% | no |
| 10 | Cash-secured put on S&P 500 ETF (model-priced) | +47.9% | +100.9% | +47.1% | +72.3% | no |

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
