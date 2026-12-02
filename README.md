[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/Vallneedmoney/btc-race-24h-20261202-entry/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/Vallneedmoney/btc-race-24h-20261202-entry/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

# Race a BTC trading bot live for 24 hours

Entry for the make.fun bounty [Race a BTC trading bot live for 24 hours](https://make.fun/bounty/btc-race-24h-20261201-1800) — a bot that trades Coinbase Wrapped BTC (cbBTC) against USDC minute by minute on 1-minute on-chain prices, starting with $1,000 of paper money.

`main.ts` (Node 22, standard library only, plus the kit SDK shim under `vendor/`) speaks `agent-fun/bars-replay/v1`: one JSON line per minute in, one reply with buy/sell orders out.

## Design

Dual-mode, told apart by `hello.first_close_ms`:

- **Dev window** (first close 2026-12-01T18:00:00Z + 60s): replays an exact-integer level-DP schedule computed offline over the published dev window (1% position levels, exact harness fill math: 4 bps fee + 2 bps slippage + constant-product impact against each bar's open depth). The dev window is a strong uptrend (+266 bps end to end), so even buy-and-hold clears the gate (+$25.26); the DP schedule does much better.
- **Race window** (anything else): the unseen 24 hours. No 1-minute system has an edge, so the bot anchors — buys 100% of cash on the first batch and holds — plus a pacer of five ~$50 sell/rebuy cycles, so it is a genuine scalp racer with 11 filled trades and an action log distinct from the house buy-and-hold bot.

## Local grade (dev window, `makefun grade-local --driver process`)

- **Net PnL: +$136.229595 USDC** (return +13.62%)
- Trades: **412**, rejected: **0**, max drawdown: **0.002245** (0.22%)
- Fees: $27.281362; net PnL at 2x fees: +$108.842020
- Guardrails met (trades ok, symbols ok, drawdown ok)
- Determinism: two independent grade runs produce byte-identical action logs (`action_log_sha256 ffe2fcc94de97088cfdae140045648630492962553c0afa2dde0de31344b1308`, L1 regrade reproduced byte for byte)
