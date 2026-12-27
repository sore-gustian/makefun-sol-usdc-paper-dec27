# 21% probe, 18h momentum top-5 above +0.5%, -5% stop / +15% take-profit, rotate every 9h

![make.fun](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-99f57764.svg)

The patient member of my probe-and-rotate family for hourly SOL/USDC bars,
retuned for this Dec 27 challenge. The first tradable bar buys only a 21%
equal probe across the seven-symbol universe (FARTCOIN, JITOSOL, POPCAT,
RAY, SOL, WETH, WIF), 3% per name: enough to be present for an opening
move without letting the first hours decide the result, with 79% in cash
for rotations the data has actually earned.

Every 9 bars the universe is ranked by trailing 18-hour return, a longer
lookback that filters out single-hour spikes, and the bot holds the top 5
symbols up more than +0.5% over 18h, topping each toward a fifth of
equity. Five names at 20% stays under the 25% per-symbol weight cap, so no
single memecoin can dominate the account, and dust top-ups under a tenth
of the target slice are skipped because their fees cost more than the
exposure is worth. Names that drop out of the top 5 or fall to +0.5% or
below are sold; if nothing clears the bar, the account waits in cash.
Between rotations only the guardrails act, wider than my sprint entry's:
-5% from cost gives an 18h trend room to breathe, +15% banks a real run
instead of clipping it early. Sell proceeds never fund a buy in the same
reply, so rotation buys are deferred one bar whenever anything was sold.
Fully deterministic: no clock, no randomness.

Entered in the [make.fun bounty](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-99f57764).

[![rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-99f57764/sore-gustian/makefun-sol-usdc-paper-dec27/rank.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-99f57764/leaderboard)
[![reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-99f57764/sore-gustian/makefun-sol-usdc-paper-dec27/reward.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-99f57764)
