# Test results — e2, Pump.fun 6H Paper Trading (608f15d5)

Every number here comes from `grade-local --driver process --worktree`
on this kit's dev window: 24 hours, 128,058 events, 10 SOL starting
capital, at most 5 open positions, buy cap 1% of a coin's real reserve
per batch, 16 orders per batch, 2-slot fill latency. The final is a
fresh 6h window, so dev numbers measure the shape of the strategy, not
a transferable score. Guardrails: a round trip of at least 0.01 SOL on
at least 20 coins, max drawdown at most 50%, net PnL above zero for a
prize. The wider variant tournament (27 measured variants) is recorded
in CANDIDATES.md.

Cutoff references: final paid cutoff +4.849 SOL; dev board cutoff
+70.30 SOL. The submitted incumbent graded +4.270 SOL dev, drawdown
44.5%, 358 fills over 104 mints, which is 0.579 SOL under the final
cutoff reference. The incumbent plus only the age-window fix (400 to
2500 slots) graded +8.267 SOL, drawdown 28.2%, 374/68, ex-top3 -6.15
SOL; eight ladder, harvest, and sizing variants on top of that fix all
graded under it.

Shipped e2: violent-momentum pullback entry, seed 12.5% of marked
equity. Neighbourhood checks at that seed — dipMax 0.91/0.93 and
ret200 1.1/1.3 — grade between +18.4 and +25.2 SOL, all at 26.3%
drawdown, so the shipped point sits on a plateau rather than a spike.

## Seed head-to-head stress audit

Method identical to the shipped stress line below: `grade-local
--driver process --worktree --stress 10`, ten block-surrogate rebuilds
of the dev window, same code with only `seedFrac` changed between runs.
One correction first: the +57.224 SOL at 25% seed in CANDIDATES.md was
the Dec 16 e2 parameter set taken as-is. This parameter set with only
the seed raised to 25% grades +38.626 SOL dev.

| Seed | Dev PnL | DD% | fills/coins | ex-top3 | stress median | p10 | p90 | best copy | copies losing |
|---|---|---|---|---|---|---|---|---|---|
| **12.5% (shipped)** | **+25.138** | **26.3** | **687/37** | **+11.87** | **-1.32** | **-6.24** | **+1.70** | **+3.44** | **7/10** |
| 17.5% | +33.132 | 31.2 | 744/37 | +13.49 | -2.70 | -6.73 | +1.22 | +3.15 | 7/10 |
| 20% | +30.597 | 30.8 | 770/37 | +10.95 | -3.03 | -6.89 | +0.41 | +1.84 | 7/10 |
| 25% | +38.626 | 34.0 | 928/37 | +12.91 | -3.20 | -7.26 | -0.17 | +0.71 | 9/10 |

Per-copy stress PnL at the shipped seed, blocks-01 to blocks-10:
-2.19, -1.32, -1.17, -5.59, -6.24, +3.44, -4.18, +1.70, +0.69, -0.93
SOL. At 25% seed the same ten copies make -3.20, -2.89, -3.27, -7.01,
-7.26, -0.17, -5.22, +0.71, -2.61, -0.93 SOL. The best copy is where
the seed choice shows most: blocks-06 pays +3.44 SOL at 12.5% seed and
loses 0.17 SOL at 25% seed.

Decision: keep 12.5%. Rank key is net PnL and drawdown is only a 50%
guardrail, so the question is which seed most often clears a paid
cutoff near +4.849 SOL in a fresh 6h window, not which seed prints the
biggest dev number. Bigger seeds win dev and lose every stress
quantile. Extra seed does not buy runner capture on rebuilt windows;
cash, the five-position slot limit, and the drawdown brake reorder
entries before a runner can use the size, while the 12/35/90/180% tier
targets that pyramid a proven winner do not depend on seed size at
all. Ex-top3 PnL moves only from +11.87 to +12.91 SOL when the seed
doubles. The 17.5% seed is the closest challenger — best ex-top3 at
+13.49 SOL, dev +33.132 — but its stress median is 1.38 SOL worse and
its p90 is 0.48 SOL worse than 12.5%, so it does not dominate either.
No seed dominates on both dev and stress; 12.5% has the fattest right
tail where the tail was actually measured, and the most drawdown
headroom against the 50% guardrail (26.3% dev against 34.0% at 25%).

## Final grade-local, shipped configuration

Re-run after the audit edits with the exact shipped files; the action
log hash matches the pre-audit run, so the audit changed documentation
and comments only, never behaviour.

```
grade-local --driver process --worktree --stress 10 (shipped)
net PnL   25.138289192 SOL  (return 2.513828919, 90% interval 10.049526305 .. 41.741125342 SOL)
top coins 3 coins made 44% of the gains; without them net PnL is 11.87 SOL
trading   687 fills over 37 coins, 38 round trips, win rate 0.421052631, max drawdown 0.263450106, 19 rejected, 16 failed
fees      1.890183097 SOL curve + 0.074235000 SOL tx; at 2x fees net PnL 20.912117902 SOL
guardrails met (37 coins hold a round trip of at least 0.010000000 SOL, drawdown ok)
stress    10 block surrogates: median -1.32, p10 -6.24, p90 1.70 SOL; 7 of 10 lost money; dev score above 10 of 10
action_log_sha256 b83bbdf0bba3e30a73bb855ab8bd0c88748630f6b7144fc92bb0a546a162f6c0
L1 regrade reproduced byte for byte
```

Process driver, not docker: the score stands, and result_sha256 differs
from the server's for that reason alone (grader Node version and image
digest are recorded in the hash).

For scale, the stress median of -1.32 SOL compares with -4.62 SOL for
the submitted incumbent and about -4.87 SOL for the age-fix variant.
The dev score still leans on this window's runners — 7 of 10 rebuilt
copies lose money and the dev score sits above all 10 — but ex-top3 PnL
is +11.87 SOL where the age-fix entry's is -6.15 SOL.

## Distance to cutoff, honestly

Dev +25.138 SOL is +20.289 SOL over the +4.849 SOL final cutoff
reference and 45.162 SOL under the +70.30 SOL dev board cutoff. Dev is
24 hours; the final is a fresh 6 hours with roughly a quarter of the
opportunities, so +25.138 does not transfer as a number. What transfers
is the shape: 37 coins traded, win rate 0.42, gains not carried by one
coin (ex-top3 +11.87 SOL), drawdown 26.3% against a 50% guardrail.

Honest predicted rank: outside the paid places, rank 11 or worse, in
the median window. No stress copy at any seed cleared +4.849 SOL — the
best was +3.44 SOL at the shipped seed, on a 24h rebuild — and 7 of 10
copies lost money with a median of -1.32 SOL. Paid places (top 10) need
the final 6h to contain one or two violent runners this filter catches
on the pullback and pyramids past +4.849 SOL. A quiet window lands
small positive to negative, with stress p10 at -6.24 SOL. That variance
is the entry: every variant that removed it graded under +8.3 SOL dev.

Audit trail for this revision: the seed table above was measured in one
session on 2026-12-16 by grading four copies of this directory that
differed only in `seedFrac` (0.125, 0.175, 0.20, 0.25), each with
`--stress 10`. The shipped directory was then re-graded unchanged and
reproduced +25.138289192 SOL with the same action_log_sha256, which is
the check that the audit itself did not move the shipped behaviour.
