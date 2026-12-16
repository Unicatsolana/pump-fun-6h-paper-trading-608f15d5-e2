# Strategy notes — Pump.fun 6H Paper Trading Sprint (Dec 17), e2

## What this entry has to beat

Two reference numbers frame every decision here. The reference final
paid cutoff is +4.849 SOL. The dev board cutoff is +70.30 SOL, which is
oracle-fitted to the dev window and not a realistic target. The
submitted incumbent graded +4.270 SOL on dev with 44.5% drawdown over
358 fills and 104 mints — 0.579 SOL under the final cutoff reference.
Fixing only its age window (seed age cap 400 to 2500 slots) graded
+8.267 SOL at 28.2% drawdown, 374 fills over 68 mints. That looked
better until the concentration was measured: without its 3 best coins
it makes -6.15 SOL, and its stress median is about -4.87 SOL. Eight
ladder, harvest, and sizing variants stacked on the age fix all graded
under the age fix alone. The full tournament is in CANDIDATES.md.

## The change that mattered

The entry filter, not the exit ladder. Shapes that get paid on this
template catch violent momentum early and pyramid it; the incumbent
seeded broad demand at 3.5% and waited for something to happen. This
entry seeds only a coin up at least 120% over roughly 200 slots that
has pulled back to 85-92% of its peak price, with a real reserve of
4-60 SOL, at least 25 trades, at least 15 distinct buyers, positive
decayed inflow, and age at most 3000 slots. The pullback band is the
point: the peak print pays the top tick of the first buying wave, and a
dip under 85% of peak on a pump.fun curve is usually the dump, not a
discount. A separate breadth lane seeds the first 24 coins at 2% of
equity purely so the 20-coin round-trip guardrail holds.

## Sizing, harvesting, exits

Seed target is 12.5% of marked equity, 1 SOL floor, built tranche by
tranche against the 1%-of-reserve per-batch buy cap. Winner tiers raise
the cost target to 12/35/90/180% of equity as the peak mark clears
1.4/2/3/4.5x; adds only happen within 1.65x average cost and while
price holds at least 70% of peak. Banks sell 40% at 2/3/5/8x marks.
Skim sells 30% above a 1.8x mark when the mark is 10% over cost, at
most every 10 slots. Exits: hard stop at 0.68x cost, 25% trail under
peak price armed at 1.8x peak mark, 350-slot time stop under 1.05x,
reserve under 1.2 SOL, decayed-flow reversal. The drawdown brake scales
targets to 0.4x past 20% drawdown and 0.2x past 32%; it shrinks new
risk without forcing exits into a mark plunge.

## Why the seed stayed at 12.5%

This was measured, not assumed. Identical code with only the seed
fraction changed, graded on this kit with `--stress 10`:

- 12.5% seed: dev +25.138 SOL, drawdown 26.3%, ex-top3 +11.87 SOL,
  stress median -1.32, p10 -6.24, p90 +1.70 SOL, 7 of 10 copies losing.
- 17.5% seed: dev +33.132 SOL, drawdown 31.2%, ex-top3 +13.49 SOL,
  stress median -2.70, p10 -6.73, p90 +1.22 SOL, 7 of 10 losing.
- 20% seed: dev +30.597 SOL, drawdown 30.8%, ex-top3 +10.95 SOL,
  stress median -3.03, p10 -6.89, p90 +0.41 SOL, 7 of 10 losing.
- 25% seed: dev +38.626 SOL, drawdown 34.0%, ex-top3 +12.91 SOL,
  stress median -3.20, p10 -7.26, p90 -0.17 SOL, 9 of 10 losing.

Rank is net PnL; drawdown is only a 50% guardrail. So the seed question
is which size most often clears a paid cutoff near +4.849 SOL in a
fresh 6h window. Bigger seeds win the dev window and lose every stress
quantile, including the single best rebuilt copy: blocks-06 makes
+3.44 SOL at 12.5% seed, +3.15 at 17.5%, +1.84 at 20%, and -0.17 at
25%. Extra seed does not buy runner capture on rebuilt windows. Cash,
the five-position slot limit, and the drawdown brake reorder which
coins get entered before a runner can use the extra size, while the
tier targets that actually pyramid a proven winner are identical at
every seed. Doubling the seed moves ex-top3 PnL only from +11.87 to
+12.91 SOL. The 17.5% seed is the closest challenger — best ex-top3,
dev +33.132 — but its stress median is 1.38 SOL worse and its p90 is
0.48 SOL worse than 12.5%, so it does not dominate. No seed dominates;
12.5% owns the fattest right tail where the tail was actually measured.

One correction for the record: the +57.224 SOL at 25% seed in
CANDIDATES.md was the Dec 16 e2 parameter set taken as-is. This
parameter set with only the seed raised to 25% grades +38.626 SOL.

## Risk, stated plainly

Dev is 24 hours; the final is a fresh 6 hours with roughly a quarter of
the opportunities. Stress copies at the shipped seed: median -1.32 SOL,
p10 -6.24, p90 +1.70, 7 of 10 losing, best copy +3.44 SOL. No stress
copy at any seed cleared the +4.849 SOL reference cutoff. The honest
prediction is a finish outside the paid places in the median window,
and inside the top 10 only if the final window contains one or two
violent runners this filter catches on the pullback and pyramids past
the cutoff. If the window is quiet, 12.5% seeds bleed through stops and
the result lands small positive to negative. That variance is the
entry: every variant that removed it graded under +8.3 SOL on dev.
