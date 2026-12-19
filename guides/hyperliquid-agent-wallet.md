# Hyperliquid Agent Wallet Setup Guide

Connect your Hyperliquid account to HypeCopy safely using an official **non-custodial Agent API Wallet** — no withdrawal permissions required.

Full interactive guide: https://hypecopy.trade/guide

## Step 1: Prepare Your Hyperliquid Account
1. Deposit USDC into your Hyperliquid wallet (`Arbitrum` bridge or native deposit).
2. Make sure your account has perpetual margin available.

## Step 2: Sign In & Authorize Agent Wallet
1. Visit https://hypecopy.trade and click the **Wallet** button in the top-right corner.
2. Sign the SIWE message to log in to your personal workspace.
3. Click **Authorize Hyperliquid Agent Wallet** and confirm the official on-chain `approveAgent` signature in your wallet.
4. Your Agent Wallet only has permission to place perpetual orders on your behalf — **it cannot withdraw or transfer funds**.

## Step 3: Create Your First Copy Strategy
1. Open the **Copy Console** (`https://hypecopy.trade/copy`) and click **+ New Copy Strategy**.
2. Choose **Hyperliquid**, **Binance**, **OKX**, or **Gate.io**, then search by trader name or wallet address.
3. Pick **Paper Funds** (free practice) or **Live Funds → Hyperliquid**.
4. Choose **Fixed Margin** or **Proportional Ratio**, leverage mode (**Follow Leverage** or **Fixed Leverage**), and optional TP/SL thresholds.
5. Start the strategy and monitor fills & PnL in real time.

## Revoking Access
You can revoke any Agent Wallet directly in Hyperliquid's official interface (`API` settings) or remove it inside HypeCopy's Wallet Settings at any time.
