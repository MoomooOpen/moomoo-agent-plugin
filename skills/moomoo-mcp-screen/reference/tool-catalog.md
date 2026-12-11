# Current MCP Tool Catalog

Observed on 2026-12-11 from `https://mcp.moomoo.com/partner/mcp` via `tools/list`. This is a discovery snapshot, not a substitute for the current tool schema; inspect the live schema for all optional arguments, nested fields, enums, limits, and pagination.

| Tool | Purpose | Required arguments |
| --- | --- | --- |
| `quote_combo_option_quote` | Query QTA for quotes based on the leg combination provided by the caller (contract + BUY/SELL + quantity). The `side` must be supplied by the caller; the BFF does not infer it from the strategy type. | `combo_list` |
| `quote_future_info` | Get basic static info for a batch of futures contracts. | `code_list` |
| `quote_ipo_list_cn` | Get the A-share IPO list (with subscription, winning and listing info). | — |
| `quote_ipo_list_hk` | Get the HK IPO list. | — |
| `quote_ipo_list_my` | Get the Malaysia IPO list. | — |
| `quote_ipo_list_sg` | Get the Singapore IPO list. | — |
| `quote_ipo_list_us` | Get the US IPO list. | — |
| `quote_option_chain` | Get the option chain for a given underlying within an expiry-date range; each record is a single CALL or PUT contract. | `symbol` |
| `quote_option_exercise_probability` | Get the historical time series of probability that an option contract finishes in-the-money at expiry. | `symbol` |
| `quote_option_expiration_date` | Get the option expiry date list for a given underlying. | `symbol` |
| `quote_option_screen` | Option screener: across one or more market categories (US/HK/JP × stock/index/future), filter all option contracts matching the strategy conditions, with sorting and pagination. Returns data.option_list[] (each item=one option contract); top-level pagination includes total (capped at 9999 when request_exact_data=0)+has_more+next_key. NOTE: when field_filter is omitted only the default four fields (volume/price/chg_ratio/implied_volatility)+option_id are returned; declare any other field explicitly. Supported market categories: US_STOCK/US_INDEX/US_FUTURE/HK_STOCK/HK_INDEX/JP_STOCK/JP_INDEX. | `strategy` |
| `quote_option_strategy` | Query combo option lists by underlying, strategy type and expiry date. Honest proxy of option_chain_frpc_svr GetComboOptionList. | `symbol`, `strategy`, `expire_time` |
| `quote_option_strategy_spread` | Query the backend spread list and default spread for an underlying + strategy + expiry. | `symbol`, `strategy`, `expire_time` |
| `quote_option_volatility` | Get an option contract's implied and historical volatility analysis time series, with summary stats and textual analysis. | `symbol` |
| `quote_referencefuture_list` | Get the list of related futures contracts for a given symbol (e.g. main / continuous futures contracts for an index). | `symbol` |
| `quote_stock_screen` | Conditional stock screener: combine N filter conditions to filter, sort, and paginate across the whole market, returning values of selected factors. Returns stock symbol, Simplified Chinese name, results (aligned with retrieve_queries; res.ival is the raw integer scaled by the multiplier); top-level pagination includes total + has_more + next_key. Supported markets: HK/US/CN/SG/CA/AU/JA/MY (KR not supported). | `screen_queries` |
| `quote_valid_combo_list` | List combinable event-contract events and the MVC ticker that must be submitted unchanged when requesting a quote. | — |
| `quote_warrant_screen` | Warrant screener (Call / Put / Bull / Bear / Inline) supporting dozens of filter dimensions plus multi-level sorting and pagination. | — |
