# Paper trading lab

**Simulated money only.** Ten rule-based strategies, each starting with an imaginary €10. No broker is connected and no real order is ever placed. This is an experiment, not investment advice.

_Last updated: 2026-12-01 10:57 UTC. Updated automatically by GitHub Actions._

## Live paper portfolio (record started 2026-11-13 03:54 UTC)

**Strategies: €100.00 → €98.05 (-1.9%)**  
**Just holding each benchmark: €100.00 → €94.34 (-5.7%)**

| # | Strategy | €10 is now | Hold instead | Holding now | Waiting order | Fills |
|---|---|---|---|---|---|---|
| 1 | Bitcoin trend following (50/200-day) | €8.75 (-12.5%) | €8.41 BTC | BTC +100% |  | 1 |
| 2 | Ether 20-day breakout | €10.00 (+0.0%) | €8.37 ETH | cash |  | 0 |
| 3 | Bitcoin intraday mean reversion (hourly) | €10.05 (+0.5%) | €8.79 BTC | BTC +100% | yes | 18 |
| 4 | S&P 500 ETF buy and hold (benchmark) | €9.81 (-1.9%) | €9.82 SPY | SPY +100% |  | 1 |
| 5 | ETF rotation, top 2 of 5, monthly | €9.77 (-2.3%) | €9.82 SPY | EFA +50%, SPY +50% |  | 1 |
| 6 | Stock momentum, top 3 of 12, monthly | €9.67 (-3.3%) | €9.82 SPY | AAPL +35%, JNJ +33%, MSFT +32% |  | 1 |
| 7 | Short-term mean reversion on S&P 500 ETF | €10.08 (+0.8%) | €9.82 SPY | cash |  | 2 |
| 8 | Futures trend, S&P / gold / oil, long-short | €10.10 (+1.0%) | €9.82 SPY | ES -33%, GC -33%, BZ -33% | yes | 8 |
| 9 | Covered call on S&P 500 ETF (model-priced) | €9.88 (-1.2%) | €9.82 SPY | shares + short call, strike 696.33, 10 trading days left |  | 1 |
| 10 | Cash-secured put on S&P 500 ETF (model-priced) | €9.96 (-0.4%) | €9.82 SPY | cash + short put, strike 669.02, 10 trading days left |  | 1 |

Risk-adjusted comparison (Sharpe, worst drop) appears once 30 daily values are recorded (11 so far).

Each strategy started in cash. "Hold instead" is €10 put into that strategy's benchmark at the same moment. Judge a strategy by its number of fills and its result against that benchmark, not by elapsed time alone: a monthly rule produces about 12 decisions a year.

### Orders waiting to be filled

Recorded now, filled at the close of the next finished price bar.

| Order | Recorded (UTC) | Instruction |
|---|---|---|
| btc_intraday-00022 | 2026-12-01 10:44 | all cash |
| futures_trend-00009 | 2026-12-01 10:57 | ES +33%, GC -33%, BZ +33% |

### Latest fills

| Order | Bar closed (UTC) | Action | Asset | Price | Value | Fee |
|---|---|---|---|---|---|---|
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
| btc_intraday-00016 | 2026-11-25 10:00 | BUY | BTC | 53,928.9610 | €9.71 | €0.0291 |
| spy_rsi2-00003 | 2026-11-24 21:30 | SELL | SPY | 658.9415 | €10.09 | €0.0101 |
| btc_intraday-00015 | 2026-11-21 18:00 | SELL | BTC | 54,803.2190 | €9.77 | €0.0293 |
| btc_intraday-00014 | 2026-11-21 08:00 | SELL | BTC | 52,923.6290 | €0.00 | €0.0000 |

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
| 1 | Bitcoin trend following (50/200-day) | 2018-01-01 → 2026-11-30 | +230.2% | +14.3% | -63.3% | 0.52 | +381.0% BTC | -80.4% | 0.60 | 18 | €1.35 |
| 2 | Ether 20-day breakout | 2018-01-01 → 2026-11-30 | +2865.7% | +46.3% | -51.5% | 0.99 | +137.5% ETH | -93.5% | 0.53 | 127 | €62.24 |
| 3 | Bitcoin intraday mean reversion (hourly) | 2024-11-13 → 2026-12-01 | -88.6% | -65.4% | -89.8% | -4.39 | -32.9% BTC | -52.8% | -0.21 | 732 | €9.68 |
| 4 | S&P 500 ETF buy and hold (benchmark) | 2018-01-02 → 2026-11-30 | +242.1% | +14.8% | -33.1% | 0.79 | +242.1% SPY | -33.1% | 0.79 | 0 | €0.00 |
| 5 | ETF rotation, top 2 of 5, monthly | 2018-01-02 → 2026-11-30 | +65.5% | +5.8% | -34.0% | 0.40 | +242.1% SPY | -33.1% | 0.79 | 228 | €0.49 |
| 6 | Stock momentum, top 3 of 12, monthly | 2018-01-02 → 2026-11-30 | +476.8% | +21.7% | -29.9% | 0.92 | +242.1% SPY | -33.1% | 0.79 | 398 | €2.05 |
| 7 | Short-term mean reversion on S&P 500 ETF | 2018-01-02 → 2026-11-30 | +17.3% | +1.8% | -12.2% | 0.31 | +242.1% SPY | -33.1% | 0.79 | 130 | €1.42 |
| 8 | Futures trend, S&P / gold / oil, long-short | 2018-01-02 → 2026-11-30 | -37.0% | -5.1% | -47.2% | -0.21 | +242.1% SPY | -33.1% | 0.79 | 1071 | €1.04 |
| 9 | Covered call on S&P 500 ETF (model-priced) | 2018-01-02 → 2026-11-30 | +200.2% | +13.1% | -28.8% | 0.83 | +242.1% SPY | -33.1% | 0.79 | 214 | €1.03 |
| 10 | Cash-secured put on S&P 500 ETF (model-priced) | 2018-01-02 → 2026-11-30 | +116.0% | +9.0% | -24.2% | 0.74 | +242.1% SPY | -33.1% | 0.79 | 214 | €1.11 |

### All 9 daily strategies together, equal money in each

| Portfolio | Per year | Worst drop | Volatility | Sharpe |
|---|---|---|---|---|
| The strategies | +21.1% | -34.4% | 26.2% | 0.86 |
| The strategies without Ether breakout | +11.4% | -24.6% | 15.9% | 0.76 |
| Each strategy's own benchmark, held | +14.6% | -41.2% | 26.4% | 0.65 |
| Everything in the S&P 500 ETF | +14.8% | -33.1% | 20.1% | 0.79 |

The combined result leans almost entirely on one strategy. Without Ether breakout the rest did not beat simply holding the S&P 500 ETF on a risk-adjusted basis.

### Consistency check: the same backtest in two halves

This is **not** an out-of-sample test: both halves were already known when the rules were written. It only shows whether a result came from one lucky stretch. The only real out-of-sample evidence is the live record above.

| # | Strategy | Before 2022: strategy | hold | From 2022: strategy | hold | Beat hold in both? |
|---|---|---|---|---|---|---|
| 1 | Bitcoin trend following (50/200-day) | +153.8% | +258.0% | +26.4% | +30.5% | no |
| 2 | Ether 20-day breakout | +1957.9% | +403.2% | +44.1% | -53.9% | yes |
| 3 | Bitcoin intraday mean reversion (hourly) | n/a | n/a | n/a | n/a | history too short |
| 4 | S&P 500 ETF buy and hold (benchmark) | +100.9% | +100.9% | +70.0% | +70.0% | is the benchmark |
| 5 | ETF rotation, top 2 of 5, monthly | +14.0% | +100.9% | +46.9% | +70.0% | no |
| 6 | Stock momentum, top 3 of 12, monthly | +156.4% | +100.9% | +124.2% | +70.0% | yes |
| 7 | Short-term mean reversion on S&P 500 ETF | +10.9% | +100.9% | +5.8% | +70.0% | no |
| 8 | Futures trend, S&P / gold / oil, long-short | -19.7% | +100.9% | -21.4% | +70.0% | no |
| 9 | Covered call on S&P 500 ETF (model-priced) | +81.6% | +100.9% | +65.2% | +70.0% | no |
| 10 | Cash-secured put on S&P 500 ETF (model-priced) | +47.9% | +100.9% | +46.0% | +70.0% | no |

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
