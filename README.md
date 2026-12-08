# SOL 24h Low: CQR-Calibrated Quantile Fan v1

[![make.fun · u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![rank](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/minhvo7332/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/rank.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![reward](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/minhvo7332/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/reward.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)

Predicts Solana's lowest price over the next 24 hours. One program,
one line: an exact price plus a short reason, written to
`/output/entry.txt`.

## Method

- **Data:** 100 daily SOL/USDT candles (Binance.us), 2026-08-31 to
  2026-12-08, embedded in `main.py`. No network, no clock, no randomness
  at grade time — the program is a pure function of its embedded data.
- **Target:** the next-day low as a drawdown off the last close,
  `d = low_t / close_{t-1} - 1`, over the 99 realised drawdowns.
- **Calibration:** split-conformal (CQR). Train on the first 2/3 of
  drawdowns, calibrate on the last 1/3 (disjoint, chronological).
  `q10` = 10th percentile of train drawdowns; conformity scores
  `E = q10 - y` on calibration; correction = 90th percentile of `E`;
  calibrated quantile `q* = q10 - correction`. The final case (the next
  24h, after 2026-12-08) is never in the fit.
- **Backtest** (rolling origin, last 30 days, expanding window, same code
  path): CQR coverage 0.17 at the 0.10 target (raw q10: 0.33), mean
  pinball 0.0129 (raw q10: 0.0160).
- **Levels:** the reason cites the two lowest recent daily lows computed
  from the embedded candles — the Dec 4 capitulation wick ($52.02) and
  the Dec 5 base ($53.03).

## Output

```
$55.06 — CQR 10th-percentile 24h low, -8.1% off the $59.92 close; holds above the $53.03 Dec 5 base, clear of the $52.02 Dec 4 wick.
```

One UTF-8 line, 132 chars (gate: 1–180). File mode 0644, dir 0755.
Deterministic: two runs produce byte-identical output (~30 ms/run).

## Run it

```sh
python3 main.py            # writes /output/entry.txt
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py   # local test override
```
