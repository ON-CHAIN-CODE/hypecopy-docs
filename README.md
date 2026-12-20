# HypeCopy — Public Documentation

> Non-custodial **Hyperliquid + Binance / OKX** Smart Money Analytics, Live Liquidation Radar & Automated Copy-Trading Platform.

- **Website**: https://hypecopy.trade
- **43s Product Demo (YouTube)**: https://youtu.be/f6DMYxNn9Fk
- **Smart Money Leaderboard**: https://hypecopy.trade/leaderboard
- **CEX Lead Traders (Binance / OKX)**: https://hypecopy.trade/cex
- **Live Liquidation Radar**: https://hypecopy.trade/liquidations
- **Interactive Setup Guide**: https://hypecopy.trade/guide
- **X (Twitter)**: https://x.com/hypecopy_trade
- **Telegram Channel**: https://t.me/hype_and_cex_copy

---

## What is HypeCopy?

HypeCopy helps perpetual traders discover top on-chain and CEX smart money, monitor live market liquidations, verify performance transparently, and automatically mirror trades with strict risk controls — **without ever giving up custody of funds**.

### Key Features
- **Hyperliquid Smart Money Leaderboard**: Real-time on-chain tracking across 47,000+ wallets by 24H / 7D / 30D / All-Time PnL, ROI, volume, equity, and open positions.
- **CEX Lead Trader Aggregation**: Live rankings and public positions across **Binance Futures** and **OKX Swap** — including **smart inference** of recent unclosed positions from order history when a Binance trader hides live positions.
- **Live Liquidation Radar**: Real-time 24/7 Binance & OKX forced liquidation feed with Long vs Short stress ratios, top liquidated coins, and exact contract value (`ctVal`) sizing.
- **Cross-Venue Mirror Copy**: Mirror Hyperliquid whales or CEX lead traders onto your own non-custodial Hyperliquid account, your own CEX API keys, or test risk-free with **$10,000 Paper Mode** funds.
- **Flexible Risk Controls**:
  - **Fixed Margin** or **Proportional Ratio** sizing with hard margin budget caps (`budget × actual leverage`)
  - **Follow Leader Leverage** (optional max cap) or **Fixed Leverage**
  - **Per-position TP / SL (ROE %)**, **Max Drawdown Stop**, and **Slippage Protection (IOC)**
  - **Reverse (Fade) Copy Mode** & real-time on-chain manual-close PnL reconciliation
- **Low-Latency Execution**: WebSocket-driven order execution for Hyperliquid via official trade-only Agent API Wallets (Unified Account & Standard Account compatible).

## Guides
- [Non-Custodial Security Architecture](SECURITY.md)
- [Hyperliquid Agent Wallet Setup Guide](guides/hyperliquid-agent-wallet.md)
- [Binance / OKX API & IP Whitelist Guide](guides/cex-api-setup.md)

---

*Note: This repository contains public user documentation only. It does not contain proprietary backend code or credentials.*
