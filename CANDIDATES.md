# Candidates tournament — e2, bounty 608f15d5

Bounty: `u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5`, paid 10,
tutup 2026-12-17T20:55Z, fee 0. Kit dev window 24h, 128,058 events.
Caps: 10 SOL, max 5 open positions, buy cap 1% of real reserve per batch,
16 orders/batch, 2-slot latency, guardrails round trip >=0.01 SOL on >=20
coins, max drawdown <=50%, PnL > 0 for a prize. Final is a fresh 6h window.

Angka yang dilawan: cutoff referensi final +4.849 SOL; dev board cutoff
+70.30 SOL (oracle-fitted, bukan target realistis). Incumbent submitted
+4.270 SOL DD 44.5% 358/104, gap -0.579 SOL ke cutoff referensi.

Semua angka grade-local --driver process --worktree di kit ini.

## Jalur 1: incumbent + age-window fix (400 -> 2500 slot)

| Variant | PnL SOL | DD% | fills/mints | ex-top3 |
|---|---|---|---|---|
| Incumbent (age 400) | +4.270 | 44.5 | 358/104 | -7.96 |
| Age 2500 saja | +8.267 | 28.2 | 374/68 | -6.15 |
| age + tiers down 35/90/170% | +1.001 | 45.8 | 350/76 | -7.66 |
| age + bank 30% rungs 1.5/2/3/5/8 | -3.997 | 47.2 | 273/76 | -5.99 |
| age + brake 20/32% x0.4/x0.2 | +1.821 | 48.1 | 413/76 | -12.06 |
| age + reserve max 60 | +4.785 | 36.4 | 410/81 | -9.01 |
| age + add peak tolerance 15% | +5.204 | 40.7 | 334/76 | -7.24 |
| age + trail giveback 25% | +5.681 | 39.3 | 374/76 | -7.41 |
| age + seed 5%/0.5 | +3.077 | 45.3 | 469/110 | -11.27 |
| age + bank fraction 50% | +6.431 | 36.4 | 381/68 | -7.67 |

Tidak ada varian ladder/harvest/sizing di atas age-fix saja. Setiap
perubahan menggeser urutan slot/cash dan runner yang sama tidak tertangkap
di ukuran yang sama. Age-fix adalah titik terbaik jalur ini, dan ex-top3
-6.15 SOL menunjukkan +8.267 bertumpu pada 3 koin.

## Jalur 2: metode momentum entry pump terbaru, diukur di kit ini

Entry dec16-e2 (ret200 >= +120%, pullback 8-15% dari peak, reserve 4-60,
seed 25% equity, tiers 12/35/90/180%, bank 40% di 2/3/5/8x, skim 30%
di atas 1.8x, trail 25% armed 1.8x, brake 20/32%) dan dec15-e3 di-grade
ulang di kit ini, bukan dipercaya dari kit mereka:

| Variant | PnL SOL | DD% | fills/mints | ex-top3 |
|---|---|---|---|---|
| dec16-e2 apa adanya (seed 25%) | +57.224 | 38.3 | 1086/37 | +24.23 |
| dec15-e3 apa adanya | +56.078 | 39.2 | 1047/37 | +25.88 |
| seed 17.5% | +33.370 | 35.3 | 879/37 | +13.63 |
| seed 15% | +25.730 | 33.1 | 750/37 | +10.61 |
| **seed 12.5% (dipilih)** | **+25.138** | **26.3** | **687/37** | **+11.87** |
| seed 10% | +20.602 | 24.7 | 721/37 | +9.81 |
| seed 15% + tiers half | +25.549 | 32.4 | 738/37 | +10.50 |
| tiers half saja (seed 25%) | +48.821 | 37.6 | 1074/37 | +18.40 |
| brake kuat 12/22% (seed 25%) | +42.831 | 38.1 | 972/37 | +14.44 |
| stop 0.72 (seed 25%) | +33.022 | 41.3 | 921/37 | +10.09 |
| seed 12.5% + brake kuat | +20.432 | 24.0 | 640/37 | +8.93 |
| seed 10% + tiers up | +11.585 | 24.7 | 625/37 | +2.68 |
| seed 10% + bank 30% rungs 1.5-8 | +11.720 | 25.0 | 709/37 | +3.98 |
| seed 10% + skim 15%/3 slot | +17.948 | 24.1 | 805/37 | +8.08 |

Seed adalah dial DD yang bekerja; tiers/brake/stop menggerakkan PnL
tanpa menurunkan DD ke bawah 28.2%. Seed 12.5% dipilih karena target
run ini dev di atas +8.267 dengan DD tidak lebih buruk dari 28.2%:
+25.138 / 26.3% memenuhi keduanya, seed 15% gagal DD, seed 10%
menyerahkan 4.5 SOL untuk 1.6 poin DD.

Tetangga seed 12.5% (anti-overfit): dipMax 0.91 +21.514, dipMax 0.93
+25.214, ret200 1.1 +24.532, ret200 1.3 +18.402, DD 26.3% di semua.
Plateau 18-25 SOL, bukan spike satu window.

## Koreksi audit seed (head-to-head stress, kode sama persis kecuali seedFrac)

Angka seed 25% +57.224 di atas adalah parameter set dec16-e2 apa adanya,
bukan set yang dikirim dengan seed saja yang dinaikkan. Diukur ulang
grade-local --stress 10: seed 12.5% dev +25.138 DD 26.3% ex-top3 +11.87
stress median -1.32 p10 -6.24 p90 +1.70 (7/10 kalah); 17.5% +33.132
DD 31.2% ex-top3 +13.49 median -2.70 p10 -6.73 p90 +1.22 (7/10);
20% +30.597 DD 30.8% ex-top3 +10.95 median -3.03 p10 -6.89 p90 +0.41
(7/10); 25% +38.626 DD 34.0% ex-top3 +12.91 median -3.20 p10 -7.26
p90 -0.17 (9/10). Seed besar menang dev, kalah semua kuantil stress
termasuk copy terbaik. Keputusan: seed tetap 12.5%. Detail TEST_RESULTS.md.
