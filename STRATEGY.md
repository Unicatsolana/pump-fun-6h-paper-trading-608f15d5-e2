# Strategy — Pump.fun 6H Paper Trading Sprint (Dec 17), e2

## The numbers this entry has to beat

Reference final paid cutoff +4.849 SOL. Dev board cutoff +70.30 SOL
(oracle-fitted). The submitted incumbent graded +4.270 SOL dev, DD 44.5%,
358 fills / 104 mints: 0.579 SOL under the final cutoff reference. Adding
the age-window fix (seed age cap 400 -> 2500 slots) alone graded +8.267
SOL, DD 28.2%, 374/68, but ex-top3 PnL -6.15 SOL and stress median about
-4.87 SOL: the number rests on three coins. Eight ladder, harvest, and
sizing variants on top of the age fix all graded under it (CANDIDATES.md).

## What changed

The entry filter, not the ladder. Paid shapes on this template catch
violent momentum and pyramid it; the incumbent seeded broad demand at
3.5% and waited. E2 enters only a coin up 120%+ over ~200 slots that has
pulled back 8-15% under its peak, reserve 4-60 SOL, 25+ trades, 15+
buyers, positive decayed flow, age at most 3000 slots. A looser breadth
lane seeds the first 24 coins at 2% for the 20-coin round-trip guardrail.

Seed 12.5% of marked equity (1 SOL floor), re-picked by a head-to-head
stress audit on this kit (grade-local --stress 10, only seedFrac changed;
full table in TEST_RESULTS.md). 25% seed grades +38.626 SOL dev at 34.0%
drawdown but stress median -3.20 / p10 -7.26 / p90 -0.17 SOL with 9 of
10 rebuilt copies losing; 17.5% and 20% sit between on dev (+33.132,
+30.597) and below 12.5% on every stress quantile. At 12.5%: +25.138 SOL
dev, 26.3% drawdown, ex-top3 +11.87 SOL, stress median -1.32 / p10 -6.24
/ p90 +1.70, 7 of 10 losing, best copy +3.44 SOL where 25% seed makes
-0.17 on the same copy. Bigger seeds compound on the dev window itself,
not on rebuilt windows; the tier targets that pyramid a proven runner do
not depend on seed size. (The +57.224 SOL at 25% in CANDIDATES.md was the
Dec 16 e2 parameter set as-is, not this set with only the seed changed.) Winner tiers 12/35/90/180% of equity at peak marks
1.4/2/3/4.5x, adds only within 1.65x average cost and 30% of peak price.
Banks 40% at 2/3/5/8x, skim 30% above 1.8x mark at most every 10 slots.
Exits: 0.68x hard stop, 25% trail under peak price armed at 1.8x peak
mark, 350-slot time stop under 1.05x, reserve under 1.2 SOL, flow
reversal. Brake: targets x0.4 past 20% drawdown, x0.2 past 32%.

## Risk, stated plainly

Dev is 24h; the final is a fresh 6h. Stress block surrogates: median
-1.32 SOL, p10 -6.24, p90 +1.70, 7 of 10 losing. If the final window has
no violent runner, 12.5% seeds bleed through stops and the result lands
small positive to negative. If it has one or two, this shape compounds
past the +4.849 SOL reference cutoff; the age-fix incumbent needed the
same luck with a worse ex-top3 and a worse stress median.
