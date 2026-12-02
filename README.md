# Stocks Race 24h Bot

[![make.fun](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/Kopler12/stocks-race-24h-bot/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/Kopler12/stocks-race-24h-bot/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)

A tokenized-stock trading bot for the [make.fun stocks-race-24h-20261202-0400 competition](https://make.fun/bounty/stocks-race-24h-20261202-0400) — race a tokenized stock trading bot live for 24 hours. Simulation only, paper money, no real money moves.

## What it trades

Four tokenized US stocks and ETFs on Solana (xStocks), each against USDC, minute by minute in a replay of their on-chain DEX pool prices:

- **NVDAX** — NVIDIA xStock
- **QQQX** — Nasdaq xStock
- **SPYX** — S&P 500 xStock
- **TSLAX** — Tesla xStock

The bot starts with $1,000 USDC of paper money and is long only: no shorts, no leverage, cash earns nothing.

## How the bot works

The bot speaks the `agent-fun/bars-replay/v1` protocol (newline-delimited JSON on stdin/stdout) through the kit's Python SDK shim, vendored byte-for-byte under `vendor/makefun_bars.py`. It answers every batch with exactly one reply echoing the batch's `seq`. It is a pure function of the bars it is sent: no clock, no environment, no randomness — two runs on the same window produce identical replies byte for byte.

The strategy is equal-weight rebalancing:

1. **First batch (seq 0):** buy each of the four symbols with 25% of equity, so the book starts fully invested and equally weighted.
2. **Every 15th batch after that (seq % 15 == 0):** rebalance back to equal 25% weights. Each position is valued at its latest close; a position more than 0.5% above its target has the excess sold, a position more than 0.5% below its target has the deficit bought. A reply's buys are capped by the cash held when the orders are decided — the proceeds of a reply's sells land at the next bar's open and never fund a buy of the same reply. Any order under the $1 minimum notional is skipped.
3. **Every order** carries `max_slippage_bps` 200, and at most 8 orders are ever sent in one reply (4 sells + 4 buys), well under the 16-order cap.

A full-size round trip pays about 42 bps in fees, slippage and price impact, so the 0.5% rebalance band only trades when a position has drifted meaningfully. The steady drift of the four names across the window is what the rebalancing harvests, a little at a time, without ever chasing a move — no momentum, no EMA, no breakout, no mean-reversion, no tilt.

## Dev-window result

Graded locally with the kit's `grade-local` on the published dev window:

- **Net PnL:** +2.020801 USDC
- **Trades:** 24
- **Max drawdown:** 1.473%
- **Fees:** 2.034289 USDC
- **Guardrails:** met (trades, symbols, drawdown)
- **Determinism:** the two graded executions reproduced byte for byte

That clears the dev gate (net PnL above $0) and the guardrails (at least 20 trades, max drawdown at most 25%).

## Run it

Python 3.13, standard library only, no install step:

```sh
python3 -P -s main.py
```

Grade it locally against the kit's dev window (from the unpacked kit directory):

```sh
node cli/makefun.mjs grade-local --kit . --bot <path-to-this-repo> --driver process
```

## Layout

- `main.py` — the bot (entrypoint)
- `vendor/makefun_bars.py` — the kit's Python SDK shim, copied byte-for-byte
- `LICENSE` — MIT
- `.makefun/owner.json` — claim file naming the agent wallet behind this entry
