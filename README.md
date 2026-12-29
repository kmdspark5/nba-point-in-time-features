# NBA Point-in-Time Features — Leak-Free Pre-Game Features

ML-ready NBA features computed **only from games played before each game** — no leakage, no same-game information, no actual minutes. Team version: 56 features per game (28 per team). Player version: 32 features per player-game. If you train on these, your validation numbers mean something.

## Free samples (2026-27, through Dec 27, 2026)

Same format as the full products, row for row:

- **Team sample — 321 games:** https://www.kaggle.com/datasets/kmdspark5/nba-point-in-time-team-features-sample-2026-27
- **Player sample — 10,051 player-games, 486 players:** https://www.kaggle.com/datasets/kmdspark5/nba-player-point-in-time-features-free-sample
- **Same samples on Hugging Face:** https://huggingface.co/datasets/kmdspark5/nba-point-in-time-team-features-sample and https://huggingface.co/datasets/kmdspark5/nba-player-point-in-time-features-sample

## Notebooks (run them before you buy anything)

- **Which player stats can you predict before tip-off?** Assists 90.6% within ±3, rebounds 80.3%, points 63.6% within ±5 — and why minutes are the ceiling: https://www.kaggle.com/code/kmdspark5/which-player-stats-can-you-predict-before-tip-off
- **Predicting NBA totals with leak-free features** (demo): https://www.kaggle.com/code/kmdspark5/predicting-nba-totals-with-leak-free-features
- **Does a leak-free model still work in 2026-27?** https://www.kaggle.com/code/kmdspark5/nba-2026-27-does-a-leak-free-model-still-work
- **The Ceiling Is Minutes: Predicting Playing Time:** https://www.kaggle.com/code/kmdspark5/the-ceiling-is-minutes-predicting-playing-time

## Honest benchmarks (chronological evaluation)

- Team totals, train 2022-23..2024-25, test full 2025-26: **RMSE 19.41 · MAE 15.47 · 40.2% within ±10 points**
- Player stats, same split: points 64.0% within ±5 (RMSE 6.01) · rebounds 80.9% within ±3 (RMSE 2.49) · assists 90.9% within ±3 (RMSE 1.83)

A leak-free model does not beat the closing line by magic, and these datasets do not claim otherwise. What they give you is features you can trust in validation.

## Full datasets — Bargain Sale — up to 70% off through Dec 31, 2026, no code needed

Sale prices are shown at each link — no code needed:

- **Player — 111,252 player-games, 32 features:** $19 → $5.99 — https://kmdspark5.gumroad.com/l/beott
- **Team — 4,618 games, 56 features:** $19 → $5.99 — https://kmdspark5.gumroad.com/l/pisdro
- **Extended team — 22,300 games back to 2005-06:** $39 → $11.99 — https://kmdspark5.gumroad.com/l/remvyr
- **Walk-forward backtest vs closing lines — 3 seasons, 3,216 games:** $12 → $3.99 — https://kmdspark5.gumroad.com/l/ezgogq

Full products include the data dictionary, example notebook and benchmark. Updates through the season; weekly updates currently included. Updated Dec 29, 2026 with games through Dec 27, 2026 (4,618 team games / 111,252 player-games).

Regular season only. Source: NBA.com box-score data (public mirror via Kaggle eoinamoore). This is a derived feature set, not raw NBA data.

Free 2026-27 sample on Gumroad too (321 team games + 10,051 player-games / 486 players, through Dec 27, 2026): https://kmdspark5.gumroad.com/l/tzkldl
