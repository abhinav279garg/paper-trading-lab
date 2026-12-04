# Paper trading lab

**Simulated money only.** Ten rule-based strategies, each starting with an imaginary €10. No broker is connected and no real order is ever placed. This is an experiment, not investment advice.

_Last updated: 2026-12-04 23:49 UTC. Updated automatically by GitHub Actions._

## Live paper portfolio (record started 2026-11-13 03:54 UTC)

**Strategies: €100.00 → €97.20 (-2.8%)**  
**Just holding each benchmark: €100.00 → €92.29 (-7.7%)**

| # | Strategy | €10 is now | Hold instead | Holding now | Waiting order | Fills |
|---|---|---|---|---|---|---|
| 1 | Bitcoin trend following (50/200-day) | €7.80 (-22.0%) | €7.50 BTC | BTC +100% |  | 1 |
| 2 | Ether 20-day breakout | €10.00 (+0.0%) | €8.16 ETH | cash |  | 0 |
| 3 | Bitcoin intraday mean reversion (hourly) | €10.03 (+0.3%) | €6.70 BTC | cash | yes | 21 |
| 4 | S&P 500 ETF buy and hold (benchmark) | €9.97 (-0.3%) | €9.99 SPY | SPY +100% |  | 1 |
| 5 | ETF rotation, top 2 of 5, monthly | €9.97 (-0.3%) | €9.99 SPY | EFA +50%, SPY +50% |  | 2 |
| 6 | Stock momentum, top 3 of 12, monthly | €9.53 (-4.7%) | €9.99 SPY | BRK +33%, JNJ +33%, WMT +33% |  | 2 |
| 7 | Short-term mean reversion on S&P 500 ETF | €10.08 (+0.8%) | €9.99 SPY | cash |  | 2 |
| 8 | Futures trend, S&P / gold / oil, long-short | €9.70 (-3.0%) | €9.99 SPY | BZ -35%, ES +34%, GC -34% | yes | 10 |
| 9 | Covered call on S&P 500 ETF (model-priced) | €10.04 (+0.4%) | €9.99 SPY | shares + short call, strike 696.33, 7 trading days left |  | 1 |
| 10 | Cash-secured put on S&P 500 ETF (model-priced) | €10.07 (+0.7%) | €9.99 SPY | cash + short put, strike 669.02, 7 trading days left |  | 1 |

Risk-adjusted comparison (Sharpe, worst drop) appears once 30 daily values are recorded (14 so far).

Each strategy started in cash. "Hold instead" is €10 put into that strategy's benchmark at the same moment. Judge a strategy by its number of fills and its result against that benchmark, not by elapsed time alone: a monthly rule produces about 12 decisions a year.

### Orders waiting to be filled

Recorded now, filled at the close of the next finished price bar.

| Order | Recorded (UTC) | Instruction |
|---|---|---|
| btc_intraday-00025 | 2026-12-04 23:49 | BTC +100% |
| futures_trend-00011 | 2026-12-03 21:35 | BZ -33%, ES +33%, GC -33% |

### Latest fills

| Order | Bar closed (UTC) | Action | Asset | Price | Value | Fee |
|---|---|---|---|---|---|---|
| btc_intraday-00024 | 2026-12-04 02:00 | SELL | BTC | 48,497.9220 | €10.06 | €0.0302 |
| futures_trend-00010 | 2026-12-03 21:30 | SELL | BZ | 83.2517 | €6.48 | €0.0032 |
| futures_trend-00010 | 2026-12-03 21:30 | BUY | GC | 3,477.9394 | €0.24 | €0.0001 |
| futures_trend-00010 | 2026-12-03 21:30 | SELL | ES | 6,858.0063 | €0.11 | €0.0001 |
| btc_intraday-00023 | 2026-12-03 12:00 | BUY | BTC | 48,395.9690 | €10.04 | €0.0301 |
| stock_momentum-00002 | 2026-12-02 21:30 | BUY | WMT | 116.8384 | €3.20 | €0.0032 |
| stock_momentum-00002 | 2026-12-02 21:30 | BUY | JNJ | 246.8239 | €0.02 | €0.0000 |
| stock_momentum-00002 | 2026-12-02 21:30 | BUY | BRK | 531.3823 | €3.20 | €0.0032 |
| stock_momentum-00002 | 2026-12-02 21:30 | SELL | MSFT | 439.6572 | €3.09 | €0.0031 |
| stock_momentum-00002 | 2026-12-02 21:30 | SELL | AAPL | 323.7875 | €3.34 | €0.0033 |
| etf_rotation-00002 | 2026-12-02 21:30 | BUY | EFA | 93.9763 | €0.00 | €0.0000 |
| etf_rotation-00002 | 2026-12-02 21:30 | SELL | SPY | 681.6743 | €0.00 | €0.0000 |
| futures_trend-00009 | 2026-12-01 21:30 | BUY | BZ | 87.0999 | €6.71 | €0.0034 |
| futures_trend-00009 | 2026-12-01 21:30 | SELL | GC | 3,333.3946 | €0.01 | €0.0000 |
| futures_trend-00009 | 2026-12-01 21:30 | BUY | ES | 6,813.6710 | €6.77 | €0.0034 |
| btc_intraday-00022 | 2026-12-01 11:00 | SELL | BTC | 56,074.5200 | €10.10 | €0.0303 |
| futures_trend-00008 | 2026-11-30 21:30 | SELL | BZ | 87.4942 | €6.84 | €0.0034 |
| futures_trend-00008 | 2026-11-30 21:30 | SELL | GC | 3,352.8761 | €0.08 | €0.0000 |
| futures_trend-00008 | 2026-11-30 21:30 | SELL | ES | 6,723.4961 | €0.05 | €0.0000 |
| btc_intraday-00021 | 2026-11-30 22:00 | BUY | BTC | 54,152.0120 | €9.76 | €0.0293 |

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
| 1 | Bitcoin trend following (50/200-day) | 2018-01-01 → 2026-12-03 | +194.6% | +12.9% | -63.3% | 0.50 | +329.1% BTC | -80.4% | 0.58 | 18 | €1.35 |
| 2 | Ether 20-day breakout | 2018-01-01 → 2026-12-03 | +2865.7% | +46.2% | -51.5% | 0.99 | +131.6% ETH | -93.5% | 0.53 | 127 | €62.24 |
| 3 | Bitcoin intraday mean reversion (hourly) | 2024-11-13 → 2026-12-04 | -90.5% | -68.1% | -90.5% | -4.52 | -48.8% BTC | -60.5% | -0.49 | 737 | €9.69 |
| 4 | S&P 500 ETF buy and hold (benchmark) | 2018-01-02 → 2026-12-03 | +247.9% | +15.0% | -33.1% | 0.80 | +247.9% SPY | -33.1% | 0.80 | 0 | €0.00 |
| 5 | ETF rotation, top 2 of 5, monthly | 2018-01-02 → 2026-12-03 | +68.9% | +6.1% | -34.0% | 0.41 | +247.9% SPY | -33.1% | 0.80 | 230 | €0.49 |
| 6 | Stock momentum, top 3 of 12, monthly | 2018-01-02 → 2026-12-03 | +468.9% | +21.5% | -29.9% | 0.91 | +247.9% SPY | -33.1% | 0.80 | 403 | €2.13 |
| 7 | Short-term mean reversion on S&P 500 ETF | 2018-01-02 → 2026-12-03 | +17.3% | +1.8% | -12.2% | 0.31 | +247.9% SPY | -33.1% | 0.80 | 130 | €1.42 |
| 8 | Futures trend, S&P / gold / oil, long-short | 2018-01-02 → 2026-12-04 | -38.3% | -5.3% | -47.2% | -0.22 | +247.9% SPY | -33.1% | 0.80 | 1077 | €1.05 |
| 9 | Covered call on S&P 500 ETF (model-priced) | 2018-01-02 → 2026-12-03 | +205.1% | +13.3% | -28.8% | 0.84 | +247.9% SPY | -33.1% | 0.80 | 214 | €1.03 |
| 10 | Cash-secured put on S&P 500 ETF (model-priced) | 2018-01-02 → 2026-12-03 | +118.2% | +9.1% | -24.2% | 0.75 | +247.9% SPY | -33.1% | 0.80 | 214 | €1.11 |

### All 9 daily strategies together, equal money in each

| Portfolio | Per year | Worst drop | Volatility | Sharpe |
|---|---|---|---|---|
| The strategies | +21.0% | -34.4% | 26.2% | 0.86 |
| The strategies without Ether breakout | +11.2% | -24.6% | 15.9% | 0.74 |
| Each strategy's own benchmark, held | +14.5% | -41.2% | 26.3% | 0.65 |
| Everything in the S&P 500 ETF | +15.0% | -33.1% | 20.1% | 0.79 |

The combined result leans almost entirely on one strategy. Without Ether breakout the rest did not beat simply holding the S&P 500 ETF on a risk-adjusted basis.

### Consistency check: the same backtest in two halves

This is **not** an out-of-sample test: both halves were already known when the rules were written. It only shows whether a result came from one lucky stretch. The only real out-of-sample evidence is the live record above.

| # | Strategy | Before 2022: strategy | hold | From 2022: strategy | hold | Beat hold in both? |
|---|---|---|---|---|---|---|
| 1 | Bitcoin trend following (50/200-day) | +153.8% | +258.0% | +12.7% | +16.4% | no |
| 2 | Ether 20-day breakout | +1957.9% | +403.2% | +44.1% | -55.0% | yes |
| 3 | Bitcoin intraday mean reversion (hourly) | n/a | n/a | n/a | n/a | history too short |
| 4 | S&P 500 ETF buy and hold (benchmark) | +100.9% | +100.9% | +72.9% | +72.9% | is the benchmark |
| 5 | ETF rotation, top 2 of 5, monthly | +14.0% | +100.9% | +49.9% | +72.9% | no |
| 6 | Stock momentum, top 3 of 12, monthly | +156.4% | +100.9% | +121.2% | +72.9% | yes |
| 7 | Short-term mean reversion on S&P 500 ETF | +10.9% | +100.9% | +5.8% | +72.9% | no |
| 8 | Futures trend, S&P / gold / oil, long-short | -19.7% | +100.9% | -23.0% | +72.9% | no |
| 9 | Covered call on S&P 500 ETF (model-priced) | +81.6% | +100.9% | +68.0% | +72.9% | no |
| 10 | Cash-secured put on S&P 500 ETF (model-priced) | +47.9% | +100.9% | +47.5% | +72.9% | no |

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
