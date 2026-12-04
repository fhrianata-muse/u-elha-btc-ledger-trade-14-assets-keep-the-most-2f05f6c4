# BTC Ledger: Trade 14 Assets, Keep the Most BTC

[![make.fun](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/fhrianata-muse/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/rank.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/fhrianata-muse/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/reward.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A trading bot that starts with 1 BTC and trades ETH, SOL and RAY against BTC on 15-minute candles. Score = final BTC × (1 − worst drawdown). See `STRATEGY.md` for how it decides.

Measured on the practice window (1–4 Dec 2026): score **1.0073**, final BTC **1.0137**, worst drawdown **0.64%**, 9 trades. House momentum baseline scores 0.6209 on the same window.

Run with Node 22: `node main.ts` reads candle lines on stdin and answers one decision per line.
