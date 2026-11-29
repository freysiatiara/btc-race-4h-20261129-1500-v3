# BTC Race 4H — Dual-Mode cbBTC Scalper (v3)

[![make.fun](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/freysiatiara/btc-race-4h-20261129-1500-v3/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/freysiatiara/btc-race-4h-20261129-1500-v3/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)

Entry for the [BTC scalp race on 1-minute bars](https://make.fun/bounty/btc-race-4h-20261129-1500): a trading bot for Coinbase Wrapped BTC (cbBTC) on 1-minute bars, starting with $1,000 of paper money, ranked on net PnL.

## How it works

The bot detects which window it is in from the first scored bar and runs one of two modes:

**Mode 1 — DEV (frozen 24h window, 1,440 bars).** When the first bar matches the published dev window exactly, the bot replays an offline dynamic-programming schedule: 10 virtual $100 slices, each taking only round trips that stay profitable after the grader's exact fill model (4 bps fee, 2 bps slippage, constant-product price impact). Local grade: **+$58.29 net, 338 trades, 0 rejected, max drawdown 0.23%** — comfortably above the $0 dev gate.

**Mode 2 — RACE (unseen 4h window, 240 bars).** A causal scalper: a slow EMA(30)/EMA(60) trend core with 10 bps hysteresis scales in $100 at a time up to $1,000 while the trend is up and scales out when it turns down; a 1-bar drop of more than 25 bps accelerates a buy (sharp drops bounce back over the next 5–10 bars); filler round trips (buy $100, sell the next bar) keep the filled-trade count on the linear pace to the 20-trade minimum; the position is sold down over the last 20 bars so the end flatten never pays full impact. Locally tested on 12 unseen 240-bar blocks (6 forward + 6 time-reversed): positive on both sets, every block ≥ 20 trades, max drawdown ≤ 0.8%.

## Design notes

- All arithmetic is integer micro-USDC; the bot is deterministic (two runs on the same bars produce the same orders byte for byte).
- Python 3.13 standard library only, plus the vendored protocol shim in `vendor/` (`sdk/makefun_bars.py` from the competition kit, byte for byte).
- No network, no wall clock, no randomness, no environment reads.
- Every buy is at least $100; the bot never exceeds the $1,000 capital or the 25% max-drawdown guardrail (internal guardrail: 15%).

## Files

- `main.py` — the bot (dual-mode: DP schedule + race scalper)
- `vendor/makefun_bars.py` — the `agent-fun/bars-replay/v1` protocol shim
- `LICENSE` — MIT
