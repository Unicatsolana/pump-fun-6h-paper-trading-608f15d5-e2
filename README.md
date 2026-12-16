# Violent-momentum pullback pyramid — Pump.fun 6H Paper Trading Sprint (Dec 17), e2

[![make.fun · u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5/Unicatsolana/pump-fun-6h-paper-trading-608f15d5/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5/Unicatsolana/pump-fun-6h-paper-trading-608f15d5/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5)

Entry e2 for this sprint. Seeds only coins up at least 120% over the last
~200 slots that have pulled back 8-15% under their peak, on a 4-60 SOL
real reserve with at least 25 trades and 15 buyers. Seed is 12.5% of
marked equity, built tranche by tranche at the 1% per-batch buy cap;
cost targets step up to 12/35/90/180% of equity as the peak mark clears
1.4/2/3/4.5x, adds only within 1.65x average cost. Banks sell 40% at
2/3/5/8x marks, skim sells 30% above a 1.8x mark, exits are a 0.68x hard
stop, 25% trail under peak price armed at 1.8x, 350-slot time stop, and
a drawdown brake scaling targets to 0.4x/0.2x past 20%/32% drawdown.

Dev grade-local on this kit: +25.138 SOL, max drawdown 26.3%, 687 fills
over 37 coins, guardrails met. Reference final paid cutoff +4.849 SOL
(gap +20.289 SOL on the 24h dev window), dev board cutoff +70.30 SOL
(gap -45.162 SOL). Seed 12.5% was kept after a head-to-head stress audit
against 17.5/20/25% seed: bigger seeds grade higher on dev (+38.626 SOL
at 25%) and worse on every stress quantile (median -3.20, p90 -0.17 SOL
against -1.32 / +1.70 at 12.5%). Tournament and stress numbers in
TEST_RESULTS.md and CANDIDATES.md. Deterministic: no clock, environment,
randomness, or network reads.
