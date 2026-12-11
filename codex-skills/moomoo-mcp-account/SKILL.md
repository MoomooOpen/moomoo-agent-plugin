---
name: moomoo-mcp-account
description: Query real, simulated, and crypto accounts; for trading requests, explain the restriction and guide manual installation of the official moomoo MCP.
---

# moomoo MCP Account Queries

Use the connected `moomoo-mcp` server for read-only account queries. Match the tool's base name to the client namespace and use the live tool schema for required parameters and enum values.

## Trading Boundary

This plugin supports account queries only, including simulated accounts. Never place, modify, cancel, or confirm real, simulated, cryptocurrency, forex, futures, options, or event-contract orders, even when the MCP server exposes such tools or the user confirms the order. Do not submit a quote request that would execute a trade.

For any trading request, explain the limitation and direct the user to manually install and authorize the official moomoo MCP server at `https://mcp.moomoo.com/mcp`, or use the moomoo app. Do not install, authenticate, or execute orders on their behalf. For Codex, the user can run:

```bash
codex mcp add moomoo-official --url https://mcp.moomoo.com/mcp
codex mcp login moomoo-official
```

The restriction is an instruction for this plugin, not a server-side access control: the remote server may still expose trading tools.

## Account Queries

| Intent | Tools |
| --- | --- |
| Choose real or simulated account | `account_authorized_trd_accs`, `sim_trade_account_list` |
| Funds and buying power | `account_funds`, `sim_trade_cash_info`, `crypto_account_total_balance`, `crypto_account_purchasing_power` |
| Positions | `account_positions`, `sim_trade_position_list` |
| Active, historical, or detailed orders | `account_orders_active`, `account_orders_history`, `account_orders_detail`, `sim_trade_order_list`, `sim_trade_history_order_list`, `crypto_account_active_orders`, `crypto_account_order_history`, `crypto_account_order_detail` |
| Fills, cash flows, and fees | `account_order_fills_today`, `account_fills_history`, `account_cash_logs`, `account_order_fees`, `crypto_account_fills`, `crypto_account_fills_history` |
| Trading capacity and margin | `account_trading_info`, `sim_trade_max_buy_sell`, `account_combo_trading_info`, `trading_margin_ratio` |

For funds, historical orders, or trading capacity, consider the corresponding real and simulated query APIs, and confirm the account selection before querying. If the request already unambiguously identifies the account, preserve that choice. For US simulated stock, ETF, and option queries, use the account's `market_id` (typically 100), not a guessed market value. Follow each tool's pagination and time-range requirements.

Read `reference/tool-catalog.md` for the latest observed query tools and their required arguments. The server's live schema takes precedence over this snapshot.
