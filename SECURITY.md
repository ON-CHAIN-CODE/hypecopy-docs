# Security Architecture

HypeCopy is designed around **non-custodial execution** and **least-privilege API access**.

## 1. Your Funds Never Leave Your Account
- **Hyperliquid**: Trades execute through the official Hyperliquid **Agent API Wallet** protocol. An Agent Wallet can only sign perpetual order actions and **cannot withdraw, transfer, or bridge funds**.
- **CEX (Binance / OKX / Gate.io)**: You only need to grant **Read + Futures Trading** permissions. **Never enable Withdrawal permissions** on any API key.

## 2. Encrypted Credential Storage
- Agent private keys and CEX API secrets are encrypted at rest using **AES-256-GCM**.
- Secrets are never returned to the frontend or logged in plaintext.

## 3. IP Whitelist Recommendation
When configuring CEX API keys, restrict access strictly to HypeCopy's dedicated outbound IP:

```text
47.239.148.80
```

## 4. Risk Controls
- Test any trader in **Paper Mode** before allocating live capital.
- Set a **Max Leverage Cap**, **TP / SL ROE %**, and **Strategy Max Drawdown Stop** to limit downside.
- You can revoke your Hyperliquid Agent Wallet or delete your CEX API key at any time directly on the exchange.
