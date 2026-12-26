# Solana 1H Breakout — Donchian/EMA Top-2

[![make.fun bounty](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c)
[![make.fun rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/shincanx/sol1h-breakout-e1-skz84d/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c)
[![make.fun reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/shincanx/sol1h-breakout-e1-skz84d/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c)

A deterministic paper-trading bot for the make.fun bounty
[Solana 1H Bar Paper Sprint (Dec 26)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c)
(house template `solana-bars-1h`, `bars-forward-72h`, ranked by `net_pnl`).
Paper money only; no real funds are traded.

## Strategy

Breakout / trend-following, cross-sectional over the 7-asset universe
(FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF), hourly bars:

- **Signal.** 20-bar Donchian channel + EMA(6)/EMA(24). An entry must close
  above the prior 20-bar high (tolerance −0.15 ATR), show positive 20-bar
  momentum in ATR units, and close above the 24-bar EMA.
- **Ranking.** Breakout distance + 0.6 × normalized momentum + 0.5 × 6-bar
  thrust, every term divided by ATR(14) so strength is comparable across
  assets with very different volatility.
- **Allocation.** Concentrated top-2, each at the 25% weight cap (50%
  deployed). Cash when no breakout is valid.
- **Exits.** Trailing stop of max(1.8%, 2.5 × ATR%) from the peak close,
  a trend break below the fast EMA, or a soft exit when a held name's
  score falls below −1.5 (hysteresis: slipping out of the top 2 alone is
  not a sell). Minimum hold 4 bars, 3-bar re-entry cooldown.
- **Guardrails.** A pace check keeps the 8-trade minimum reachable in a
  quiet window at half size; no new buys in the last 4 of the 72 scored
  bars; entry slippage capped at 250bp, exits at 500bp.

## Local iteration (kit dev window + synthetic regimes)

Approximate harness simulation (next-open fills, 10bp fee, 5bp slippage,
pool-depth impact, 25% weight cap, end flatten), capital 10,000 USDC.
Dev window is a broad fall (assets −3%..−15%, buy-and-hold ≈ −863):

| Variant | Dev 136 PnL | Dev 72-slice median | Synthetic 72 median/mean | Trades |
|---|---:|---:|---:|---:|
| Channel 12, top-2 | −362 | −262 | +55 / +105 | 44 |
| Channel 24, top-2 | −245 | −163 | +125 / +94 | 22 |
| Channel 48, top-2 | −138 | −90 | −87 / −23 | 12 |
| Channel 20, top-1 | −103 (chan24) | −73 | +67 / +57 | 10 |
| Channel 20, top-4 (chan12) | −543 | −329 | +21 / +218 | 62 |
| **Chosen: channel 20, top-2, hysteresis** | **−173** | **−128** | **+185 / +187 (16/20 positive)** | **20** |

On the last-72-bars reading of dev (64 warm-up + 72 scored) the chosen
bot scores ≈ −196 with 12 trades and 1.8% max drawdown, ahead of the
buy-and-hold baseline (≈ −260 on that window) but far below the current
dev leaderboard's paid zone (rank 10 ≈ 1,247, top ≈ 3,142), which a
robust, non-overfit breakout does not reach in a falling window. The
parameters were picked for cross-regime robustness, not dev fit.

## Running

The grader runs `python3 -P -s main.py`; the bot speaks the
`agent-fun/bars-replay/v1` line protocol on stdin/stdout. Standard library
only, no network, no clock, no randomness — two runs on the same bars are
byte-identical.

## License

MIT — see [LICENSE](LICENSE).
