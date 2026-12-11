# Current MCP Tool Catalog

Observed on 2026-12-11 from `https://mcp.moomoo.com/partner/mcp` via `tools/list`. This is a discovery snapshot, not a substitute for the current tool schema; inspect the live schema for all optional arguments, nested fields, enums, limits, and pagination.

| Tool | Purpose | Required arguments |
| --- | --- | --- |
| `get_stock_intraday_time_series` | Get intraday time-share data for a stock for the current trading day (realtime quote, subscription required). | `symbol` |
| `quote_cur_kline` | Get the latest N K-line entries for a symbol. | `symbol`, `num` |
| `quote_equity_related_etf` | Look up ETFs holding a given equity as a constituent along with the stock's weight in each ETF. | `symbol` |
| `quote_history_kline` | Get historical K-line data for a specified time range, with pagination toward earlier data. | `symbol`, `end` |
| `quote_market_snapshot` | Batch get market snapshots for the symbols (realtime quote, subscription required, up to 400 codes per call). Returns: stock symbol/name, update_time (ms), last/open/high/low/previous-close/5-minute close prices, volume/turnover, turnover rate/amplitude/volume ratio/order ratio, security status, listing date, best bid-ask price-volume, 52-week and historical high/low, total shares/market cap/floating shares/floating market cap/PE/PE_TTM/PB/dividend and yield, net asset/per share/net profit/EPS/EY, index constituents up/down/flat counts, suspension flag, average price; warrant section; trust/fund section; lot size; option section; index/plate/future valid flags; future_ex_data; pre-market/after-hours/overnight sections. The qta field set is aligned with SDK get_market_snapshot. | `code_list` |
| `quote_market_state` | Get the current market trading state for a batch of stocks (open / closed / pre-market / after-hours, etc.). | `code_list` |
| `quote_modify_user_security` | Modify the user's custom stock list. | `op`, `code_list` |
| `quote_order_book` | Get the realtime order book (bid/ask depth) for a stock symbol; subscription required. | `code` |
| `quote_owner_plate` | Get the industry/concept sectors that a single stock belongs to. | `symbol` |
| `quote_plate_indicator` | Get historical constituent indicators for a plate or index, ordered by bar time ascending: total/rising/falling stocks, 52-week highs/lows, and stocks above MA200. | `symbol`, `begin_time`, `end_time` |
| `quote_plate_list` | Get all sectors/plates under a specified market and plate class (plate ID is the stock ID and can be subscribed). | `market`, `plate_class` |
| `quote_plate_stock` | Get the list of stock members under a specific plate, with rich sorting and pagination. | `plate_code` |
| `quote_rt_ticker` | Get tick-by-tick trades for a stock (realtime quote, subscription required). | `symbol` |
| `quote_search_hot_stocks` | Get the real-time trending searched stocks ranking. | — |
| `quote_search_hot_topics` | Get real-time trending search topics and keywords. | — |
| `quote_search_quote` | Search quote instruments (stocks / ETFs / plates / indexes / options / futures) by keyword. | `keyword` |
| `quote_similar_kline` | Find historical K-line patterns similar to the given symbol's recent price action and get subsequent return statistics (similar_count, up_count, down_count, max_up_pct, max_down_pct, and top similar_stocks). | `symbol` |
| `quote_stock_basicinfo` | Get basic static information for a batch of stocks/ETFs/options/futures/warrants. Returns: stock symbol, name, lot size, instrument type (STOCK/ETF/WARRANT/option/future/etc.), listing date, internal stock_id, suspension flag, security lifecycle state, option contract size, futures main-contract flag, warrant sub-type, underlying stock code for derivatives. Returns only static reference data plus suspension flag; no quotes/K-lines/fundamentals. | `code_list` |
| `quote_stock_quote` | Batch get realtime stock quotes for the symbols (realtime quote, subscription required). Returns: stock symbol/name, data_time (ms exchange time), data_date (market timezone), last/open/high/low/previous-close prices, volume/turnover, turnover rate, amplitude, security status/suspension/dark-pool status, listing date; option_ex_data (strike/contract size/open interest/IV/premium/Delta/Gamma/Vega/Theta/Rho/net open interest/contract nominal value/owner lot multiplier/contract multiplier/index option type/expiry-date distance/American-European); future_ex_data (last settlement/position/position change); pre_market/after_market/overnight sub-objects. Leaner field set than quote.market_snapshot, better for multi-symbol polling. | `code_list` |
| `quote_system_indicator_python_doc_details` | Return full Python text for system indicators by guid. | `guids` |
| `quote_system_indicator_python_docs` | List published system indicators that have Python source for one locale. | — |
| `quote_trading_days` | Get the trading calendar of the specified market for the [start, end] range. | `market`, `start`, `end` |
| `quote_unusual_derivatives` | Retrieve a summary of derivatives anomalies for a single symbol over the past N calendar days (Hong Kong stock warrants' open interest ratio/distribution and options' large orders/volatility/price-volume/sentiment/comprehensive signals; corresponds to OpenD get_derivative_unusual). | `symbol` |
| `quote_unusual_technical` | Obtains a technical anomaly summary for a single symbol over the past N calendar days (including candlestick pattern and technical indicator anomalies), corresponding to OpenD get_technical_unusual. | `symbol` |
| `quote_user_security` | Retrieve the list of watchlist symbols under a specified group | `group_name` |
| `quote_user_security_group` | Retrieve the list of user‑defined stock groupings. The input parameter group_type can be set to ALL (default), CUSTOM, or SYSTEM for filtering. Only visible groups are returned; hidden groups are excluded. Position, Forex, and Fund groups are not included in the results. | — |
| `quote_volume_profile` | Compute a full volume-profile snapshot with POC, VAH, VAL and up/down volume per price row. | `symbol`, `begin_time`, `end_time` |
