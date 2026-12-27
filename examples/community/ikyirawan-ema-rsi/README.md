# EMA-RSI Trend Filter (ikyirawan)

Hackathon strategy concept for Bytex, based on examples/reference/ema-cross.json.

## Idea
- Trend: EMA fast 9 crosses above EMA slow 21 = long bias; cross below = flat/short bias.
- Filter: only enter long when RSI(14) is 50-70 (momentum confirmed, not overbought); only enter short when RSI is 30-50.
- Risk: ATR-based stop (2x ATR14), take profit 3x ATR14, max 1 position, fixed fractional sizing 1% risk per trade.
- Venue-agnostic: same rules for backtest, paper, and live; no live keys in repo.

## Run report (27 Dec 2026)
- Fork: https://github.com/ikyirawan/bytex (commit 0cc833d)
- CI run: https://github.com/ikyirawan/bytex/actions/runs/52073479447
- Build and test ubuntu-latest: success 12m36s
- Build and test windows-latest: success 12m33s
- Build and test macos-latest: cancelled, runner not acquired after multiple attempts (capacity), not a code failure
- Hackathon quick start (macOS) and Pack: skipped as a consequence
- Artifacts: test-results-ubuntu-latest 1.89 MB, test-results-windows-latest 1.88 MB

## Next
Re-run macOS job, then backtest this config on BTCUSDT 1h and publish metrics (return, max drawdown, Sharpe, trades) before any live use. Not financial advice.
