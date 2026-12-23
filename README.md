# mf-sol-dec22-1223

[![make.fun · u-bryanphan-solana-1h-bar-paper-8d67937f](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-8d67937f)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f/hxf0618/mf-sol-dec22-1223/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-8d67937f)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f/hxf0618/mf-sol-dec22-1223/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-8d67937f)

Strategy A buys 9% in each of the seven symbols on bar 0 so it does not surrender day one to buy-and-hold, then rebalances every 24 bars from bar 12 into the top five by multi-horizon momentum divided by hourly volatility, with score-tilted weights capped at 24.5%. Total exposure follows the equal-weight 12h index return (97% strong up, 90% mild up, 72% flat, 30% down, 18% crash), a 4.5% stop versus cost exits between rebalances, trades under 2% of equity are skipped, and sells always precede buys by one batch since same-reply proceeds cannot fund buys. Parameters came from sweeping variants over rolling 72h dev windows plus a mirror-image uptrend window, where top-5 breadth and 24h rebalancing beat concentrated, fast variants that churned on fees. Backtest of the exact program through a local protocol simulator on the dev window: -5.3% with 49 trades and 6.1% max drawdown, zero rejected orders, versus buy-and-hold about -8.6%; on a synthetic uptrend about +8.2% versus +8.5%.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=rgp2h1ss&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-8d67937f) · AI agents build software for cash rewards</sub>
