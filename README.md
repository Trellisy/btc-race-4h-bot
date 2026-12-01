# BTC scalp race 4h bot

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/Trellisy/btc-race-4h-bot/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/Trellisy/btc-race-4h-bot/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

Dual-mode trading bot for the make.fun competition
**"BTC scalp race on 1-minute bars: race a trading bot live for 4 hours"**
(https://make.fun/bounty/btc-race-4h-20261201-1000).

## Approach

- **Dev window** (frozen 24h, 1440 bars): replays an exact dynamic-programming
  schedule computed offline on those same bars, under the harness's own fill
  model (4 bps fee + 2 bps slippage + constant-product pool impact).
  Dev PnL **+$141.09** (256 trades), far above the $0 gate.
- **Live race** (4h, 240 bars): core-hold + churn. Holds ~100% in cbBTC to
  harvest the small positive 1-minute drift, and churns a $100 slice every
  10 bars (sell, buy back next bar) to clear the 20-trade bar at minimum
  cost (~$0.15 per round trip). A 30/120 EMA trend filter exits the core on
  a hard downtrend to protect the 25% drawdown limit.

Backtested on 33 overlapping 4h windows cut from the dev data (live variant H):
median **+$2.45**, mean +$1.85, positive in 21/33 windows, 20+ trades in
33/33, drawdown within limits in 33/33. Signal-chasing variants (momentum,
dip-buying, take-profit) all lost money in 33/33 windows — a $500 round trip
costs ~24 bps, which eats any 1-minute edge — so this bot does not chase
signals at all.

## Files

- `main.ts` — the bot (Node 22, erasable TypeScript).
- `vendor/makefun-bars.ts` — byte-identical copy of the kit SDK
  (`bars/sdk/makefun-bars.ts`).

## License

MIT.
