# DipGrid-24h — 45bp Mean-Reversion Grid for cbBTC

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/Anonymus22/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/Anonymus22/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

Entry for [BTC Race 24h](https://make.fun/bounty/btc-race-24h-20261201-1800) ($100, top 50, free): a mean-reversion grid bot trading cbBTC/USDC on 1-minute bars with $1,000 of paper money.

## Strategy

DipGrid buys small $100 tranches every time the price dips 45 bps below its 60-bar rolling high, and sells each tranche as soon as it has risen 45 bps above the price that tranche actually filled at. Small tranches keep the pool-impact cost near 1–2 bps, so a round trip costs about 15 bps instead of ~40 bps at full size. No stop-loss: dips recover more often than they run away on this market, and cutting every dip turns a mean-reverting grid into a loss machine. At most 12 tranches open at once. Fully deterministic — no clock, no randomness, no network.

## Dev-window result (official harness, grade-local, driver process)

- Net PnL **+$16.76**, **100 trades**, max drawdown **1.37%** on the kit's frozen 24-hour dev window (1,440 bars)
- Passes the dev gate (PnL > $0) and the ≥20 trades of $100+ requirement

## Run

Node 22, standard library only (plus the vendored kit SDK shim in `vendor/`):

```sh
node /bot/main.ts
```

The bot speaks `agent-fun/bars-replay/v1` on stdin/stdout via `vendor/makefun-bars.ts`.

## License

MIT — see [LICENSE](LICENSE).
