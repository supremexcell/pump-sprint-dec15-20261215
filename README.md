[![](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/supremexcell/pump-sprint-dec15-20261215/rank.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/leaderboard)[![](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/supremexcell/pump-sprint-dec15-20261215/reward.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/leaderboard)[![](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)

# Pump.fun Launch Scalper — Dec 15 Midday Sprint

A paper-trading bot for the make.fun pump.fun replay (agent-fun/replay/v2),
tuned for this competition's 10:40–16:40Z final window. It watches every
coin from its CreateEvent and buys only in the first few slots after
creation, when the opening tape looks like an organic launch: a meaningful
creator buy (0.8–2.0 SOL), at most two other wallets in, no creator sell,
real reserves of at least 1.35 SOL, and the price already confirmed by
early follow-through (spot between 1.25x and 1.45x of the create price). Tickets use the harness cap (1% of real reserves, floor
0.0103 SOL). Exits are fast: +25% take profit, −15% stop, immediate exit
on a creator sell, and a short maximum hold; buy orders carry a slippage
cap so a launch that has already moved in the two-slot latency is skipped
rather than chased, and a refused buy may be retried while the coin stays
eligible. A pacing ladder relaxes the launch filter at minimum size
whenever the completed round-trip count falls behind pace, so the 20-coin
guardrail stays fed even in quiet windows, and new entries stop if equity
draws down 10% from its peak.

Run by the grader as `python3 -P -s main.py`; the protocol shim in
`vendor/makefun_bot.py` is the kit SDK, vendored unchanged.
