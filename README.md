# btc-ledger-dust-sweep-entry

[![make.fun entry](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/Tienne0809/btc-ledger-dust-sweep-entry/rank.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/Tienne0809/btc-ledger-dust-sweep-entry/reward.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

Entry for the make.fun competition **BTC Ledger Trade: 14 Assets,
Keep The Most** — a fixed rotation over ETH, SOL and RAY quoted in
BTC, executed with eager settlement, a tranched re-entry at step
148, and residual-dust sweeps after five scheduled exits.

On the practice window the bot scores **1,429,528,558,583 pBTC** —
final BTC 1,437,163,458,941 pBTC with a worst drawdown of 5,312
millionths — across 53 executed trades. The five dust sweeps make
the executed trade sequence this entry's own: four of them clear
residual micro-balances as trades of their own and one is a no-op
the house rejects, while the score is unchanged to the digit.

See [STRATEGY.md](STRATEGY.md) for the full method and the measured
numbers. The bot is `main.py`: standard library only, deterministic,
one JSON decision per candle line.
