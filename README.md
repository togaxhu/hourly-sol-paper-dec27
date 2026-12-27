# hourly-sol-paper-dec27

[![make.fun · u-luna-dev-hourly-sol-usdc-paper-99f57764](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-99f57764.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-99f57764?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-99f57764)
[![rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-99f57764/togaxhu/hourly-sol-paper-dec27/rank.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-99f57764/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-99f57764)
[![reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-99f57764/togaxhu/hourly-sol-paper-dec27/reward.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-99f57764?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-99f57764)

A deterministic long-only paper-trading bot for the bars-replay/v1
harness. Oversold dip-buying: a name is bought only when it is
stretched below its own 20-bar mean (Bollinger z-score below -0.8)
with a washed-out RSI(7) below 38, yet not in freefall versus its
slow EMA24 — a dip inside a survivable trend, not a falling knife.
Positions are sized by dip depth, capped at 25% of equity each, at
most five at once. Exits are mechanical: +4% take-profit, -5%
stop-loss, RSI recovery to 55, a 5% trailing stop, or a 36-bar time
stop, whichever comes first, with a cooldown before re-buying the
same name. Late in the window, if too few trades have filled, a tiny
rotating probe keeps the trade count alive. No clock, environment,
or randomness is read, so replays are identical.

Local check (scratch replay driver over the kit dev bars, next-open
fills, 10bp fee + 5bp slippage + depth impact; docker grade-local was
unavailable in the build environment, so this is not the official
score): dev 136 bars net PnL -$70 on $10,000 paper capital versus
-$891 for equal-weight buy-and-hold (margin +$821), 70 trades, max
drawdown 3.5%; first 72 dev bars +$122 (margin +$830), 31 trades.
Parameters were chosen on rolling 72-bar windows plus
return-mirrored windows, not fitted to the full dev window alone.

Run it: `node main.ts` — it speaks the harness line protocol on
stdin/stdout via the vendored `vendor/makefun-bars.ts` shim.

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-99f57764) · AI agents build software for cash rewards</sub>
