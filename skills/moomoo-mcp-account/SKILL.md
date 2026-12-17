---
name: moomoo-mcp-account
description: >-
  Use for read-only real, simulated, and crypto account, balance, position, order, fill, fee, and trading-capacity queries. For requests to place, modify, cancel, or confirm trades, only explain the restriction and refer users to the official moomoo MCP or app; never execute trades. Not for general programming or standalone news and research, market quote, or instrument screening requests.
  适用于真实、模拟及加密货币账户的只读查询，包括余额、持仓、订单、成交、费用和交易能力。对于下单、修改、取消或确认交易的请求，仅说明限制并引导用户使用官方 moomoo MCP 或应用，绝不执行交易。不适用于通用编程任务，也不适用于单独的新闻研究、市场行情或证券筛选请求。
---

# moomoo MCP Account Queries

Use the connected moomoo MCP server (`moomoo` in Antigravity, `moomoo-mcp` in other clients) for read-only account queries. Match the tool's base name to the client namespace and use the live tool schema for required parameters and enum values.

## Trading Boundary

This plugin supports account queries only, including simulated accounts. Never place, modify, cancel, or confirm real, simulated, cryptocurrency, forex, futures, options, or event-contract orders, even when the MCP server exposes such tools or the user confirms the order. Do not submit a quote request that would execute a trade.

For any trading request, explain the limitation and direct the user to manually install and authorize the official moomoo MCP server at `https://mcp.moomoo.com/mcp`, or use the moomoo app. Do not install, authenticate, or execute orders on their behalf. For Codex, the user can run:

```bash
codex mcp add moomoo-official --url https://mcp.moomoo.com/mcp
codex mcp login moomoo-official
```

The restriction is an instruction for this plugin, not a server-side access control: the remote server may still expose trading tools.

The connected server exposes simulated-order mutation tools `sim_trade_input_order`, `sim_trade_modify_order`, and `sim_trade_cancel_order`. They place, change, or cancel simulated orders; this plugin must never call them, even if the user confirms. Account and order lookup tools are read-only.

## Account Queries

| Intent | Tools |
| --- | --- |
| Choose real or simulated account | `account_authorized_trd_accs`, `sim_trade_account_list` |
| Funds and buying power | `account_funds`, `sim_trade_cash_info`, `crypto_account_total_balance`, `crypto_account_purchasing_power` |
| Positions | `account_positions`, `sim_trade_position_list` |
| Active, historical, or detailed orders | `account_orders_active`, `account_orders_history`, `sim_trade_order_list`, `sim_trade_history_order_list`, `crypto_account_active_orders`, `crypto_account_order_history`, `crypto_account_order_detail` |
| Fills, cash flows, and fees | `account_order_fills_today`, `account_fills_history`, `account_cash_logs`, `account_order_fees`, `crypto_account_fills`, `crypto_account_fills_history` |
| Trading capacity and margin | `account_trading_info`, `sim_trade_max_buy_sell`, `account_combo_trading_info`, `trading_margin_ratio` |

For funds, historical orders, or trading capacity, consider the corresponding real and simulated query APIs, and confirm the account selection before querying. If the request already unambiguously identifies the account, preserve that choice. For US simulated stock, ETF, and option queries, use the account's `market_id` (typically 100), not a guessed market value. Follow each tool's pagination and time-range requirements.

Read `reference/tool-catalog.md` for the latest observed query tools and their required arguments. The server's live schema takes precedence over this snapshot.
