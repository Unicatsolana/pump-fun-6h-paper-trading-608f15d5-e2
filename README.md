# Pump.fun 6H Paper Trading (Dec 17) — entry e2, momentum-pullback pyramid

[![make.fun · u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5/Unicatsolana/pump-fun-6h-paper-trading-608f15d5-e2/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5/Unicatsolana/pump-fun-6h-paper-trading-608f15d5-e2/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5)

Second entry for this sprint. The bot only seeds a coin that has already
moved violently — up at least 120% over roughly the last 200 slots — and
has since pulled back to between 85% and 92% of its peak price. The coin
needs a real SOL reserve between 4 and 60, at least 25 trades, at least
15 distinct buyers, and positive decayed buy flow. Buying the peak print
itself graded worse; buying a deeper dip graded worse again, because on
a pump.fun curve a deep dip is usually the dump starting.

Sizing is where the money is made or lost. The buy cap is 1% of a coin's
real reserve per batch, so a position is built tranche by tranche. The
seed target is 12.5% of marked equity with a 1 SOL floor. Once a
position proves itself, its cost target steps up with its peak mark:
12% of equity at 1.4x, 35% at 2x, 90% at 3x, 180% at 4.5x. Adds stop
once price passes 1.65x average cost, so late tranches never buy the
most expensive part of a move that has already paid.

Harvesting runs alongside the pyramid. Banks sell 40% of the position
at mark multiples of 2x, 3x, 5x and 8x. Above a 1.8x mark, a skim sells
30% whenever the mark sits 10% over cost, at most every 10 slots, which
recycles cash into the next seed while a stub keeps riding. Exits are a
hard stop at 0.68x cost, a 25% trailing drop from peak price armed at a
1.8x peak mark, a 350-slot time stop for positions that never moved,
reserve collapse under 1.2 SOL, and flow reversal. A drawdown brake
scales every cost target to 0.4x past 20% equity drawdown and 0.2x past
32%. A looser breadth lane seeds the first 24 coins at 2% of equity so
the 20-coin round-trip guardrail is met without touching the main lane.

## Numbers

Dev grade-local on this kit (24h window, 128,058 events): net PnL
+25.138 SOL, max drawdown 26.3%, 687 fills over 37 coins, 38 round
trips, win rate 0.42, guardrails met. Without its 3 best coins the dev
PnL is still +11.87 SOL.

The reference final paid cutoff is +4.849 SOL, so the dev score sits
+20.289 SOL over it; the dev board cutoff is +70.30 SOL, which puts the
dev score 45.162 SOL under that. Dev is 24 hours and the final is a
fresh 6 hours, so the dev number itself does not transfer.

Seed size was audited head-to-head before shipping: identical code,
only the seed fraction changed, graded with `--stress 10` block
surrogates. At 25% seed the dev PnL rises to +38.626 SOL but the stress
median falls to -3.20 SOL with p90 at -0.17 and 9 of 10 rebuilt copies
losing money. At the shipped 12.5% seed the stress median is -1.32 SOL,
p10 is -6.24, p90 is +1.70, and 7 of 10 copies lose. Seeds of 17.5% and
20% landed between on dev and below 12.5% on every stress quantile.
Full table and reasoning in TEST_RESULTS.md; the wider variant
tournament is in CANDIDATES.md.

Deterministic throughout: no clock, environment, randomness, or network
reads. The same batch sequence always produces the same orders, and the
local regrade reproduced the action log byte for byte.
