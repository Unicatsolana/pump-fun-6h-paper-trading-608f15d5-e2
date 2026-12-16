# Test results — e2, Pump.fun 6H Paper Trading (608f15d5)

All runs `grade-local --driver process --worktree` on this kit's dev window
(24h, 128,058 events, 10 SOL, 5 open positions, buy cap 1% of real reserve
per batch). Final is a fresh 6h window; dev numbers measure shape.
Guardrails: round trip >=0.01 SOL on >=20 coins, max drawdown <=50%,
PnL > 0 for a prize. Full tournament (27 measured variants): CANDIDATES.md.

Cutoff references: final paid cutoff +4.849 SOL; dev board cutoff
+70.30 SOL. Incumbent submitted +4.270 SOL, DD 44.5%, 358/104, gap
-0.579 SOL to the final cutoff reference. Incumbent + age-window fix
(400 -> 2500 slots) alone: +8.267 SOL, DD 28.2%, 374/68, ex-top3 -6.15;
eight ladder/harvest/sizing variants on top of it all graded under it.

Shipped e2: violent-momentum entry from the Dec 16 e2 method, seed
12.5% of marked equity. Neighbourhood at seed 12.5%: dipMax 0.91/0.93
and ret200 1.1/1.3 grade +18.4 to +25.2 SOL, all DD 26.3%.

## Seed head-to-head (stress audit, only seedFrac changed)

Same method as the shipped stress line: `grade-local --driver process
--worktree --stress 10`, 10 block-surrogate rebuilds of the dev window,
identical code except seedFrac. The +57.224 SOL / DD 38.3% at 25% seed
in CANDIDATES.md was the Dec 16 e2 parameter set as-is; this parameter
set with only the seed raised to 25% grades +38.626 SOL.

| Seed | Dev PnL | DD% | fills/coins | ex-top3 | stress median | p10 | p90 | best copy | copies losing |
|---|---|---|---|---|---|---|---|---|---|
| **12.5% (shipped)** | **+25.138** | **26.3** | **687/37** | **+11.87** | **-1.32** | **-6.24** | **+1.70** | **+3.44** | **7/10** |
| 17.5% | +33.132 | 31.2 | 744/37 | +13.49 | -2.70 | -6.73 | +1.22 | +3.15 | 7/10 |
| 20% | +30.597 | 30.8 | 770/37 | +10.95 | -3.03 | -6.89 | +0.41 | +1.84 | 7/10 |
| 25% | +38.626 | 34.0 | 928/37 | +12.91 | -3.20 | -7.26 | -0.17 | +0.71 | 9/10 |

Decision: keep 12.5%. Rank key is net PnL and drawdown is only a 50%
guardrail, so the question is which seed most often clears a paid
cutoff near +4.849 SOL in a fresh 6h window, not which seed has the
prettiest dev number. Bigger seeds win dev and lose every stress
quantile, including the best rebuilt copy (blocks-06: +3.44 at 12.5%,
+3.15 at 17.5%, +1.84 at 20%, -0.17 at 25%). Extra seed does not buy
runner capture on rebuilt windows; cash, the 5-position slot limit and
the drawdown brake reorder entries before a runner can use the size,
while the 12/35/90/180% tier targets that pyramid a proven winner are
the same at any seed. Ex-top3 moves only +11.87 -> +12.91 SOL for a
doubled seed. 17.5% is the closest challenger (best ex-top3, dev
+33.132) but its stress median is 1.38 SOL worse and its p90 0.48 SOL
worse than 12.5%, so it does not dominate. No seed dominates; 12.5%
has the fattest right tail where it was actually measured.

## Final grade-local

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

Process driver, not docker: score stands, result_sha256 differs from the
server's for that reason alone.

Stress median -1.32 SOL against the incumbent's -4.62 and the age-fix
partial median -4.87: the dev score still leans on this window's runners
(7 of 10 rebuilt copies lose, dev above all 10), but ex-top3 PnL is
+11.87 SOL where the age-fix entry's is -6.15.

## Distance to cutoff, honestly

Dev +25.138 SOL is +20.289 SOL over the +4.849 SOL final cutoff reference
and 45.162 SOL under the +70.30 SOL dev board cutoff. Dev is 24h, the
final is a fresh 6h with roughly a quarter of the opportunities, so
+25.138 does not transfer as a number. What transfers: 37 coins, win
rate 0.42, gains not carried by one coin (ex-top3 +11.87), drawdown
26.3% against a 50% guardrail. Honest predicted rank: outside the paid
places (rank 11+) in the median window. No stress copy at any seed
cleared +4.849 SOL (best +3.44 at the shipped seed, on a 24h rebuild),
and 7 of 10 copies lost money, median -1.32 SOL. Paid places (top 10)
need the final 6h to contain one or two violent runners this filter
catches on the pullback and pyramids past +4.849 SOL; that right tail
is the entry, and every variant that removed the variance graded under
+8.3 SOL dev.
