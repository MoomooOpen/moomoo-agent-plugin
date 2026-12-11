# Current MCP Tool Catalog

Observed on 2026-12-11 from `https://mcp.moomoo.com/partner/mcp` via `tools/list`. This is a discovery snapshot, not a substitute for the current tool schema; inspect the live schema for all optional arguments, nested fields, enums, limits, and pagination.

| Tool | Purpose | Required arguments |
| --- | --- | --- |
| `news_search` | Full-text keyword search for news (articles / announcements / reports). Internally chains global_search_entry.GetNewsSearch and news_distribution_svr.BatchGetNewsInfo to return complete news items with abstract, HTML content, source, and attachments in one call. | `keyword` |
| `quote_ark_stock_detail_daily` | ARK per-stock daily holding series (chart). Reverse-chronological shares / weight / change / trade value / close / market value. | `code` |
| `quote_capital_distribution` | Get the intraday capital distribution by order size, returning cumulative inflow/outflow per size bucket for the day. | `symbol` |
| `quote_capital_flow` | Get intraday (minute-level) capital inflow/outflow time series for a stock. | `symbol` |
| `quote_capital_flow_history` | Get historical capital inflow/outflow for a stock at daily/weekly/monthly granularity. | `symbol` |
| `quote_community_search` | Search Niuniuquan community content (FEED discussions / TOPICS / LIVE streams) by keyword or asset name, and return a structured list. | `keyword` |
| `quote_company_executive_background` | Get the detailed background biography of a single executive. | `symbol`, `leader_name` |
| `quote_company_executives` | Get the list of company executives with basic tenure info. | `symbol` |
| `quote_company_operational_efficiency` | Get historical company operational efficiency metrics. | `symbol` |
| `quote_company_profile` | Get the company profile as a list of tag pairs (overview, listing info, key metrics, etc.). | `symbol` |
| `quote_corporate_actions_buybacks` | Get historical share buyback records of a company (returns either HK or A-share data depending on the symbol's market). | `symbol` |
| `quote_corporate_actions_dividends` | Get the dividend history of a stock (per stock_id, up to 100 records, no pagination). | `symbol` |
| `quote_corporate_actions_rehab` | Get stock ex-rights / ex-dividend (Rehab) event details for client-side price adjustment. | `symbol` |
| `quote_corporate_actions_stock_splits` | Get detailed stock split/consolidation events for HK stocks (split / consolidation / consolidation-then-split / split-then-consolidation). | `symbol` |
| `quote_daily_short_volume` | Get the daily short-selling trading data for the symbol (single endpoint routed by market for HK/US; HK and US field sets differ in semantics). | `symbol` |
| `quote_economic_calendar_hot` | Get the intraday hot/trending economic data list for a given date. | — |
| `quote_economic_calendar_search` | Search economic calendar data by type (economic data / market close / economic events / rights & interests), returning a structured list. | `keyword`, `search_type` |
| `quote_financials_earnings_price_history` | Get the stock's price performance on each historical earnings disclosure day and adjacent offset days. | `symbol` |
| `quote_financials_earnings_price_move` | Get a daily quote sequence centered on each earnings disclosure day across multiple earnings periods. | `symbol` |
| `quote_financials_revenue_breakdown` | Get the company's revenue breakdown by product / industry / region / business for a fiscal period. | `symbol` |
| `quote_financials_statements` | Get a company's income statement / balance sheet / cash flow statement / key indicators by fiscal period. | `symbol` |
| `quote_insider_holder_list` | Get the company insider (executive/director) holding list and statistics (OpenD fan-outs OwnerInsiderHolderList + OwnerInsiderStatistics internally). | `symbol` |
| `quote_insider_trade_list` | Get the trading record list for company insiders (directors/executives/5%+ shareholders).g. HK.09988 Alibaba, some AU/CA names); A-shares, most HK stocks, ETFs/funds and indexes have no such filings and return empty trades. | `symbol` |
| `quote_jp_short_credit` | Get Japanese stock margin trading (short-selling / margin-buying / net difference) weekly position history (JP market only). | `symbol` |
| `quote_jp_short_deposit` | Get daily Japan Securities Finance (JSF) stock loan and margin position data (JP market only). | `symbol` |
| `quote_research_analyst_consensus` | Get analyst consensus rating and target price for a stock. | `symbol` |
| `quote_research_dimension_summary` | Rating history grouped by institution or analyst UID. | `uid` |
| `quote_research_dimension_summary_v2` | Dimension summary v2: one latest rating per symbol. | `uid` |
| `quote_research_institution_info` | Rating-institution profiles by UID. | `uids` |
| `quote_research_institution_ratings` | Ratings published by one institution. | `institution_uid` |
| `quote_research_latest_ratings` | Latest institution ratings. market is US or CA. | — |
| `quote_research_morningstar_report` | Get the Morningstar comprehensive rating report for a single stock (star rating, fair value, economic moat, uncertainty, capital allocation, plus analyst commentary). | `symbol` |
| `quote_research_rating_change` | Analyst rating-change list for US/CA, filterable by upgrade / downgrade / new rating. | — |
| `quote_research_rating_search` | Search rating institutions or analysts. search_type: INSTITUTION / ANALYST. | `keyword` |
| `quote_research_rating_summary` | Get an analyst rating summary for a single stock, aggregated by institution or by analyst. | `symbol` |
| `quote_research_top_analysts` | Top analysts. Returns star ratings, success rates and excess returns; rates are percentages. | — |
| `quote_risk_free_rate` | Get HK, US and JP risk-free rates. Omit rate_time for the latest values, or supply integer Unix seconds to query the nearest recorded rates. | — |
| `quote_shareholders_holder_detail` | Get the shareholder holding-detail list for the specified stock, supporting filtering by holder type / report period / shareholder ID, and sorting. | `symbol` |
| `quote_shareholders_holding_changes` | Get shareholder holding-change records, supporting multi-dimensional sorting and filtering. | `symbol` |
| `quote_shareholders_institutional` | Get institutional shareholding statistics for a stock (aggregated by report period; one period = one quarter). | `symbol` |
| `quote_shareholders_overview` | Obtain an overview of the shareholdings of the company's shareholders. | `symbol` |
| `quote_short_interest` | Get the short-interest data of the stock (HK/US, single endpoint routed by market). | `symbol` |
| `quote_stock_connect_cumulative` | Cumulative 1/5/20/60-day Stock Connect net inflow for a single channel. | `channel` |
| `quote_stock_connect_history` | Historical daily/weekly/monthly/quarterly Stock Connect net-inflow series. | `channel` |
| `quote_stock_connect_hold_ratio` | Per-stock Stock Connect holding shares and ratio time series. | `symbol` |
| `quote_stock_connect_intraday` | Intraday Stock Connect net-inflow time series. | `channel` |
| `quote_stock_connect_rank` | Stock Connect per-stock net-inflow ranking. | `market` |
| `quote_stock_connect_stock_flow` | Per-stock Stock Connect net inflow for latest day/week/month/quarter. | `symbol` |
| `quote_stock_connect_trade_top10` | Stock Connect top-10 most active names by turnover. | `channel` |
| `quote_top_ten_brokers` | Get the top ten buy/sell brokers (realtime broker tracking), split into net-buy and net-sell groups, up to 10 entries each. | `symbol` |
| `quote_top_ten_brokers_history` | Get historical top ten buy/sell brokers (top-ten holdings on a specified past trading day), split into net-buy and net-sell groups, up to 10 entries each. | `symbol`, `days_before` |
| `quote_unusual_capital` | Obtain a summary of recent financial activity for a single symbol over the past N calendar days (including fund distribution, buying/selling brokers, capital flows, and changes in short-selling volume/ratio), corresponding to OpenD get_financial_unusual. | `symbol` |
| `quote_valuation_detail` | Get the valuation metrics (PE/PB/PS) and historical trend for a stock/index. Equity returns: valuation_type, last_update_time (seconds) plus string (market timezone yyyy-MM-dd HH:mm:ss), trend (current_value / average_value / avg±1σ / forward_value / valuation_percentile / historical_items[{value, time, time_str, plate_value}]), market_distribution (sections / total / ranking / average_value / median_value), plate_distribution (plate symbol / plate_name / plate average / rank within plate / number of constituents / stock_items[{symbol, name, value, market_cap}]), profit_growth_rate (financial_ttm_multiple / market_cap_multiple / year_count / conclusion_detailed resolved English copy via i18n / profit_data[...]). | `symbol` |
| `quote_valuation_index_component_stock_list` | Get the constituent-stock list for index valuation (index path; aligned with the index scenario of SDK get_valuation_plate_stock_list). | `symbol` |
| `quote_valuation_index_stock_plate_list` | Get the plate list that the index constituents belong to (aligned with the plate_list returned on the first request of SDK get_valuation_plate_stock_list for the index scenario). | `symbol` |
| `quote_valuation_plate_stock_list` | Get the constituent-stock valuation list of an industry plate (industry plates only, markets HK/US/SH/SZ; non-industry plates or ordinary stocks return no_data). | `symbol` |
