# CEX API Key & IP Whitelist Guide

Follow these steps to bind **Binance Futures**, **OKX Swap**, or **Gate.io Futures** API keys safely for direct copy trading.

> **Security Rule**: Always restrict API keys to HypeCopy's outbound IP **`47.239.148.80`** and **NEVER enable Withdrawal permissions**.

Interactive guide with App/Web toggles: https://hypecopy.trade/guide

---

## Binance Futures
1. Open Binance → **API Management** → **Create API** → choose **System generated**.
2. Label it (e.g., `HypeCopy`) and complete 2FA verification.
3. Click **Edit restrictions**:
   - Check **Enable Reading**
   - Check **Enable Futures**
   - Leave **Enable Withdrawals** **UNCHECKED**
4. Under **IP access restrictions**, choose **Restrict access to trusted IPs only** and enter:
   ```text
   47.239.148.80
   ```
5. Save and copy your `API Key` and `Secret Key` into HypeCopy → **Wallet Settings → CEX API**.

## OKX Swap
1. Open OKX → **API** → **Create V5 API Key**.
2. Purpose: **API trading**.
3. Permissions: **Read** + **Trade** (do **NOT** enable Withdraw).
4. IP Address Allowlist:
   ```text
   47.239.148.80
   ```
5. Enter `API Key`, `Secret Key`, and `Passphrase` into HypeCopy → **Wallet Settings → CEX API**.

## Gate.io Futures
1. Open Gate.io → **API Management** → **Create API Key**.
2. Select **API v4 Key**.
3. Permissions: **Futures (Read & Write)** only. Disable Withdraw.
4. IP Whitelist:
   ```text
   47.239.148.80
   ```
5. Enter `API Key` and `API Secret` into HypeCopy → **Wallet Settings → CEX API**.

---

## Troubleshooting
- **Signature / IP error**: Double-check there are no extra spaces around `47.239.148.80` or your API key/secret.
- **Unlisted coin on Hyperliquid**: When mirroring CEX positions onto Hyperliquid, coins not listed on Hyperliquid are automatically skipped and logged safely.
