# Pump.fun Paper Sprint entry (conservative rewrite)

A deterministic paper-trading bot for the make.fun bounties
[Pump.fun 6H Paper Sprint: Sharpest](https://make.fun/c/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
and
[Pump.fun Paper Sprint: Sharpest 6H](https://make.fun/c/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe).

![bounty](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3.svg)
![rank](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/Frrostless/makefun-pump-1143/rank.svg)
![reward](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/Frrostless/makefun-pump-1143/reward.svg)

![bounty](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe.svg)
![rank](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe/Frrostless/makefun-pump-1143/rank.svg)
![reward](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe/Frrostless/makefun-pump-1143/reward.svg)

Strategy: confirmed-momentum scalps on pump.fun bonding curves with
small depth-capped sizing (0.05 SOL tranches, at most 0.15 SOL per coin,
0.75 SOL total exposure, at most 24 momentum buys in the whole run) and
a hard 3% drawdown budget — marked equity at 99% of the starting
capital stops momentum entries, at 97.2% (or 3% below the equity peak)
everything is sold. Entries need a measured net inflow of at least
3.0 SOL over a 40-slot window with at least 10 buys from 8 distinct
buyers on a curve holding at least 15 SOL of real reserve, price within
2% of the window high after an 18–65% rise, and accelerating flow.
Winners pyramid only after a further +6% step; exits run on creator
sells, flow fade, a −4% stop, a trailing stop armed at +5% that exits
3.5% below the peak, a half take-profit at +12%, and a 220-slot time
stop. Small 0.01 SOL probe round trips on deep curves (at least 30 SOL
of real reserve, at most two per batch) keep the 20-coin guardrail
banked. Decisions depend only on the replay stream, so two runs
produce identical order logs.

Paper trading only; no real funds.
