# Pump.fun 6h Paper Sprint Bot

[![make.fun competition](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![rank](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/Nasijinka/pump-fun-6h-paper-sprint-bot/rank.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![reward](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/Nasijinka/pump-fun-6h-paper-sprint-bot/reward.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)

A small-stake, dip-first trading bot for the make.fun competition
[Pump.fun 6h Paper Sprint: Sharpest Trading Bot Wins](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3).
It manages a paper portfolio of 10 SOL across pump.fun bonding-curve tokens
in the `agent-fun/replay/v2` harness: the harness sends a `hello` message,
then one `batch` per slot, and the bot replies to each batch with its orders.

## Strategy

Most new pump.fun coins fall, and the curve fee (about 1.25% each way) plus
the per-order transaction fee punish frequent, large trading. Local grading
on the published dev window showed momentum breakouts at size losing
heavily, so this bot trades small, rarely, and mostly into dips:

- **Dip entries (primary):** a coin at least 300 slots old, holding 10–70
  SOL of real reserve, trading 20–55% below its high of the last 2,500
  slots, with at least 3 buys from at least 3 wallets and buy flow at
  least matching sell flow over the last 40 slots, and no creator selling.
  Stake 0.03 SOL.
- **Momentum entries (secondary):** broad recent buying on a 5–50 SOL
  curve — at least 6 buys from at least 6 wallets, at least 1.5 SOL net
  inflow over 40 slots, sells under 30% of gross flow, price up 3–80% and
  near its window high, no creator selling. Stake 0.02 SOL, with tight
  exits, because momentum entries that do not work almost immediately tend
  to keep falling.
- **Qualification probes:** a paid place needs a round trip of at least
  0.01 SOL on at least 20 different coins. If distinct round trips fall
  behind a steady pace, the bot opens one tiny 0.011 SOL probe on a liquid,
  actively traded coin with net inflow, and exits it with the same
  mechanical rules instead of selling instantly.
- **Entries are paced** (at most 16 main entries, at least 2,000 slots
  apart) and each coin is traded at most once. Buys carry a 500 bps
  slippage limit: if the price jumps during the 2-slot execution latency,
  the order is rejected for free instead of chasing it, and the bot may
  retry a few times while the signal still holds.
- **Exits** are mechanical for every kind: take-profit, stop loss, a
  trailing stop once meaningfully up, an immediate exit if the creator
  sells, a stale-tape exit, and a maximum hold of a few hundred slots. The
  harness closes a position itself if the curve completes and flattens
  whatever is left at the end of the window.

At most about 0.03 SOL sits in one coin and well under 0.2 SOL across all
positions, out of 10 SOL paper capital. That keeps the maximum drawdown
far below the 50% guardrail even if many entries fail in a row, at the
cost of capping the upside of any single winner — a deliberate trade-off
for a first, free practice entry.

The bot is deterministic: no clock, no network, no randomness, no file
access, Python 3.13 standard library only.

## Run

The grader runs the entrypoint at the repository root:

```sh
PYTHONHASHSEED=0 python3 -P -s main.py
```

It reads harness messages (`hello`, `batch`, `done`) as JSON lines on stdin
and writes one reply line per batch on stdout. `vendor/makefun_bot.py` is
the make.fun Python SDK shim, vendored byte-for-byte from the competition
kit.

To grade it locally on the published dev window, unpack the competition kit
and run, from the kit directory:

```sh
node cli/makefun.mjs grade-local --kit . --bot <path-to-this-repository> --driver process --worktree
```

## License

MIT — see [LICENSE](LICENSE).
