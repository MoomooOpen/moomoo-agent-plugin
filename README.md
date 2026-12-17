# moomoo MCP Plugin

[English](#moomoo-mcp-plugin) | [简体中文](#简体中文)

moomoo MCP plugin for quotes, stock screening, news, and read-only account queries. Compatible with **Grok Build**, **Claude Code**, **Cursor**, **Codex**, **Antigravity**, and the **Agent Plugins** open standard.

## Directory Structure

```
moomoo-agent-plugin/
├── plugin.json                        # Agent Plugins open standard manifest
├── mcp.json                           # Cursor MCP config
├── .mcp.json                          # Codex / Claude Code MCP config
├── mcp_config.json                    # Antigravity MCP config
├── assets/
│   └── moomoo.png                     # Plugin icon
├── .claude-plugin/
│   ├── plugin.json                    # Claude Code plugin manifest
│   └── marketplace.json               # Claude Code marketplace registration
├── .cursor-plugin/
│   ├── plugin.json                    # Cursor plugin manifest
│   └── marketplace.json               # Cursor Team Marketplace registration
├── .codex-plugin/
│   └── plugin.json                    # Codex plugin manifest
├── .antigravity-plugin/
│   └── plugin.json                    # Antigravity plugin manifest
├── .agents/plugins/
│   └── marketplace.json               # Codex marketplace registration
└── skills/
    ├── moomoo-mcp-quote/
    │   ├── SKILL.md                   # Quotes: prices / K-lines / order book / time & sales / sectors / watchlist
    │   └── reference/
    │       ├── quote-realtime.md      # Real-time quote reference
    │       ├── quote-tick.md          # Tick-by-tick / time-sharing reference
    │       └── quote-watchlist.md     # Watchlist / sector reference
    ├── moomoo-mcp-screen/
    │   ├── SKILL.md                   # Screening: stocks / warrants / options / IPO
    │   └── reference/
    │       ├── quote-screening.md     # Stock screening reference
    │       ├── quote-options.md       # Option screening reference
    │       └── quote-futures-warrants.md  # Futures / warrant reference
    ├── moomoo-mcp-news/
    │   ├── SKILL.md                   # Research: news / financials / valuation / shareholders / capital flow
    │   └── reference/
    │       ├── quote-news.md          # News / community reference
    │       ├── quote-financials.md    # Financial statements reference
    │       ├── quote-research.md      # Research / ratings reference
    │       ├── quote-shareholders.md  # Shareholder holdings reference
    │       ├── quote-capital.md       # Capital flow reference
    │       ├── quote-corporate-actions.md  # Corporate actions reference
    │       └── quote-short-broker.md  # Short selling / broker reference
    └── moomoo-mcp-account/
        ├── SKILL.md                   # Real / simulated / crypto account queries only
        └── reference/
            └── tool-catalog.md        # Account query tools
```

Each skill also includes a `reference/tool-catalog.md` snapshot of the available tools.

## Platform Compatibility

| Platform | Manifest | MCP Config | Marketplace |
|----------|----------|------------|-------------|
| **Grok Build** | Root `plugin.json` | `.mcp.json` | xAI Plugin Marketplace (after approval) |
| **Claude Code** | `.claude-plugin/plugin.json` | `.mcp.json` | `.claude-plugin/marketplace.json` |
| **Cursor** | `.cursor-plugin/plugin.json` | `mcp.json` | `.cursor-plugin/marketplace.json` |
| **Codex** | `.codex-plugin/plugin.json` | `.mcp.json` | `.agents/plugins/marketplace.json` |
| **Antigravity** | `.antigravity-plugin/plugin.json` | `mcp_config.json` | Local configuration; marketplace status unverified |
| **Agent Plugins** | Root `plugin.json` | `mcp.json` | — |

Each platform reads its own manifest and MCP config independently. Claude Code, Cursor, Codex, and Antigravity use the shared `skills/` directory. The shared skills allow account queries but instruct the assistant not to place, modify, cancel, or confirm trades on any client.

## MCP Server

All platforms connect to the same remote MCP service:

```
https://mcp.moomoo.com/partner/mcp
```

Protocol: Streamable HTTP (some clients display this as HTTP)

## Authentication, Permissions, and Network Access

The hosted MCP server uses an OAuth authorization-code flow with PKCE. Users authenticate on Moomoo-owned pages and authorize access for their own eligible account. Passwords and MFA codes are entered only on Moomoo pages; this repository contains no user credentials, API keys, OAuth tokens, executables, install scripts, or lifecycle hooks. The MCP client stores OAuth tokens according to that client's own credential-storage policy.

Runtime network endpoints:

- `https://mcp.moomoo.com/partner/mcp` — MCP requests; the same host provides OAuth discovery
- `https://webapi.moomoo.com/oauth2/*` — OAuth client registration, authorization, token, and revocation operations
- `https://passport.moomoo.com` — Moomoo sign-in and MFA during authorization
- `https://open.moomoo.com` — product documentation and account authorization pages

The service advertises quote read/write, trade read/write, and account-scoped permissions. The authorization screen is the source of truth for the access requested in a particular client session. Do not continue if the requested access exceeds what you intend to use.

Depending on the tools used, requests may include security symbols and query parameters, or account identifiers, balances, positions, order details, and execution records. This data is sent to Moomoo's hosted MCP service to fulfill the user's request; it is not stored in this repository.

## Account Queries and Trading

This plugin supports real, simulated, and crypto account queries only. Its skills must not place, modify, cancel, or confirm orders, including simulated orders. Product, market-data, and account availability depend on region, account eligibility, subscriptions, and granted OAuth permissions.

These are skill instructions, not server-side access controls: the configured remote server may expose order tools and request trade-write permissions. Users should review the authorization screen and any client-side tool restrictions. To trade, users must manually install and authorize the official moomoo MCP server at `https://mcp.moomoo.com/mcp`, or use the moomoo app. For example, in Codex:

```bash
codex mcp add moomoo-official --url https://mcp.moomoo.com/mcp
codex mcp login moomoo-official
```

## Installation

### Grok Build

After marketplace approval, open `/marketplace` in Grok Build and install `moomoo-mcp`. For local testing from a checked-out copy, start Grok Build with `--plugin-dir /path/to/moomoo-agent-plugin`.

### Claude Code

```bash
/plugin marketplace add MoomooOpen/moomoo-agent-plugin
```

Or submit via the [plugin directory submission](https://clau.de/plugin-directory-submission).

### Cursor

In Dashboard → Plugins → Add Marketplace, enter the repository URL:
```
https://github.com/MoomooOpen/moomoo-agent-plugin.git
```
Cursor automatically reads `.cursor-plugin/marketplace.json`.

### Codex

```bash
codex plugin marketplace add MoomooOpen/moomoo-agent-plugin
```

### Antigravity

From a local checkout, validate and install the plugin:

```bash
agy plugin validate .
agy plugin install .
agy plugin list
```

Antigravity discovers the four skills in `skills/` and loads the server from `mcp_config.json`. Connect the server and complete the moomoo OAuth flow when prompted. The shared skills limit personal-account operations to queries and do not execute trades. OAuth compatibility with the local and Remote Agents callback URLs must be verified with the server before distribution.

Antigravity uses `moomoo` as both the plugin name and MCP server key. Its `mcp_moomoo_moomoo_` tool prefix leaves 46 characters for tool names under the 64-character limit. Other clients retain the `moomoo-mcp` server key.

Other clients' root configuration files remain in the repository. Antigravity warns that it ignores or shadows these files; `--strict` treats the warnings as errors. Marketplace submission and publication status must be verified separately.

### Agent Plugins

Any tool supporting the [Agent Plugins](https://agent-plugins.org) standard can discover the plugin via the root `plugin.json`.

## Features

### Market Data (moomoo-mcp-quote)
- Real-time quotes, market snapshots
- Daily / weekly / monthly / minute K-lines
- Order book depth (LV1 / LV2)
- Time-sharing charts, tick-by-tick trades
- Market state, trading calendar
- Watchlist management, sector constituents

### Stock Screening (moomoo-mcp-screen)
- Multi-factor stock screening (valuation / price change / financials / technical patterns / holdings — 120+ dimensions)
- Warrant / CBBC screening
- Option screener
- IPO listings for HK / US / A-share / SG / MY markets

### Research & News (moomoo-mcp-news)
- News / announcements / research report search
- Economic calendar (hot events + search)
- Financial statements, revenue breakdown
- PE / PB / PS valuation analysis
- Analyst ratings, Morningstar reports
- Shareholder / institutional / insider holdings
- Capital flow, short selling data
- Option chain / volatility / exercise probability

### Account Queries (moomoo-mcp-account)
- Real, simulated, and crypto account funds, positions, orders, and fills
- No order execution, modification, cancellation, or confirmation
- Multi-market support (HK / US / A-share / SG / JP / CA / Futures / Options)

## Supported Markets

| Code | Market |
|------|--------|
| HK | Hong Kong |
| US | United States |
| SH / SZ | China A-shares |
| SG | Singapore |
| JP | Japan |
| CA | Canada |
| AU | Australia |
| MY | Malaysia |
| KR | South Korea |

## How It Works

1. When the IDE / CLI starts, it scans the corresponding marketplace or plugin manifest
2. Discovers the moomoo-mcp plugin and pulls it via git from `https://github.com/MoomooOpen/moomoo-agent-plugin.git`
3. The user sees it in the plugin directory and can install / enable it
4. Once installed, loads the MCP config, connects to `https://mcp.moomoo.com/partner/mcp`, and loads skills

## Marketplace Configuration

### Claude Code (.claude-plugin/marketplace.json)

- `plugins[].source` — Pulled via git URL: `https://github.com/MoomooOpen/moomoo-agent-plugin.git`
- Plugin is enabled via `/plugin install` or settings.json

### Codex (.agents/plugins/marketplace.json)

- `source: "git-subdir"` — Pulls the repo via git; `path: "./"` points to the repo root; `ref: "main"` specifies the branch
- `installation: "AVAILABLE"` — User can choose to install
- `authentication: "ON_INSTALL"` — Triggers OAuth authentication on install

### Cursor (.cursor-plugin/marketplace.json)

- `plugins[].source` — Pulled via git URL: `https://github.com/MoomooOpen/moomoo-agent-plugin.git`
- `metadata.pluginRoot: "."` — Plugin root is the repository root

## License

[MIT](LICENSE)

## 简体中文

moomoo MCP 插件提供行情、股票筛选、新闻和只读账户查询功能，兼容 **Grok Build**、**Claude Code**、**Cursor**、**Codex**、**Antigravity** 和 **Agent Plugins** 开放标准。

### 目录结构

完整目录结构见上方英文部分。`skills/` 包含账户查询、新闻研究、行情和股票筛选四个共享技能；每个技能的 `reference/tool-catalog.md` 保存可用工具目录快照。各平台使用各自的插件清单、市场清单和 MCP 配置。

### 平台兼容性

| 平台 | 插件清单 | MCP 配置 | 插件市场 |
| --- | --- | --- | --- |
| **Grok Build** | 根目录 `plugin.json` | `.mcp.json` | xAI Plugin Marketplace（审核通过后） |
| **Claude Code** | `.claude-plugin/plugin.json` | `.mcp.json` | `.claude-plugin/marketplace.json` |
| **Cursor** | `.cursor-plugin/plugin.json` | `mcp.json` | `.cursor-plugin/marketplace.json` |
| **Codex** | `.codex-plugin/plugin.json` | `.mcp.json` | `.agents/plugins/marketplace.json` |
| **Antigravity** | `.antigravity-plugin/plugin.json` | `mcp_config.json` | 本地配置；市场发布状态尚未确认 |
| **Agent Plugins** | 根目录 `plugin.json` | `mcp.json` | — |

各平台独立读取对应的清单和 MCP 配置。Claude Code、Cursor、Codex 和 Antigravity 使用共享的 `skills/` 目录。这些技能允许账户查询，但指示助手不得下单、修改、取消或确认交易。

### MCP 服务

所有平台连接同一个远程 MCP 服务：

```text
https://mcp.moomoo.com/partner/mcp
```

协议为 Streamable HTTP，部分客户端将其显示为 HTTP。

### 认证、权限和网络访问

托管 MCP 服务采用带 PKCE 的 OAuth 授权码流程。用户在 moomoo 自有页面登录，并授权访问本人符合条件的账户。密码和多因素认证代码仅在 moomoo 页面输入；本仓库不包含用户凭证、API 密钥、OAuth 令牌、可执行文件、安装脚本或生命周期钩子。MCP 客户端按照自身凭证存储策略保存 OAuth 令牌。

运行时网络端点：

- `https://mcp.moomoo.com/partner/mcp`：MCP 请求；同一主机提供 OAuth 发现服务。
- `https://webapi.moomoo.com/oauth2/*`：OAuth 客户端注册、授权、令牌和撤销操作。
- `https://passport.moomoo.com`：授权期间的 moomoo 登录和多因素认证。
- `https://open.moomoo.com`：产品文档和账户授权页面。

服务声明了行情读写、交易读写及账户范围的权限。具体客户端会话请求的权限以授权页面为准；如果请求超出你的使用意图，请勿继续授权。

根据所用工具，请求可能包含证券代码和查询参数，也可能包含账户标识、余额、持仓、订单详情及成交记录。这些数据会发送至 moomoo 托管 MCP 服务以完成请求，不会存储在本仓库中。

### 账户查询与交易

本插件仅支持真实、模拟和加密货币账户查询。其技能不得下单、修改、取消或确认订单，包括模拟订单。产品、行情数据和账户的可用性取决于地区、账户资格、订阅和已授予的 OAuth 权限。

这些限制属于技能指令，**不是服务端访问控制**：配置的远程服务可能暴露订单工具并请求交易写入权限。请检查授权页面及客户端的工具限制。如需交易，请手动安装并授权官方 moomoo MCP 服务 `https://mcp.moomoo.com/mcp`，或使用 moomoo App。例如，在 Codex 中：

```bash
codex mcp add moomoo-official --url https://mcp.moomoo.com/mcp
codex mcp login moomoo-official
```

### 安装

#### Grok Build

市场审核通过后，在 Grok Build 中打开 `/marketplace` 并安装 `moomoo-mcp`。如需从本地检出的代码进行测试，请使用 `--plugin-dir /path/to/moomoo-agent-plugin` 启动 Grok Build。

#### Claude Code

```bash
/plugin marketplace add MoomooOpen/moomoo-agent-plugin
```

也可通过[插件目录提交页面](https://clau.de/plugin-directory-submission)提交。

#### Cursor

在 Dashboard → Plugins → Add Marketplace 中输入仓库地址：

```text
https://github.com/MoomooOpen/moomoo-agent-plugin.git
```

Cursor 会自动读取 `.cursor-plugin/marketplace.json`。

#### Codex

```bash
codex plugin marketplace add MoomooOpen/moomoo-agent-plugin
```

#### Antigravity

在本地检出的仓库中，验证并安装插件：

```bash
agy plugin validate .
agy plugin install .
agy plugin list
```

Antigravity 从 `skills/` 发现四个技能，并从 `mcp_config.json` 加载服务。连接服务后，按提示完成 moomoo OAuth 授权。共享技能将个人账户操作限制为查询，不执行交易。发布前需与服务端验证本地及 Remote Agents 回调地址的 OAuth 兼容性。

Antigravity 的插件名称和 MCP 服务键均为 `moomoo`。工具前缀 `mcp_moomoo_moomoo_` 在 64 字符限制内为工具名称保留 46 个字符；其他客户端继续使用 `moomoo-mcp` 服务键。

仓库保留其他客户端的根目录配置。Antigravity 会对忽略或遮蔽这些配置发出警告；`--strict` 会将警告视为错误。市场提交和发布状态需要另行确认。

#### Agent Plugins

支持 [Agent Plugins](https://agent-plugins.org) 标准的工具可以通过根目录 `plugin.json` 发现插件。

### 功能

#### 行情数据（`moomoo-mcp-quote`）

- 实时行情、市场快照，日线、周线、月线和分钟 K 线。
- 买卖盘深度（LV1 / LV2）、分时图和逐笔成交。
- 市场状态、交易日历、自选股管理和板块成分股。

#### 股票筛选（`moomoo-mcp-screen`）

- 多因子选股，涵盖估值、涨跌、财务、技术形态和持仓等 120 多个维度。
- 涡轮 / 牛熊证及期权筛选。
- 港股、美股、A 股、新加坡和马来西亚 IPO 列表。

#### 研究与新闻（`moomoo-mcp-news`）

- 新闻、公告、研究报告搜索及经济日历。
- 财务报表、收入构成、PE / PB / PS 估值、分析师评级和 Morningstar 报告。
- 股东、机构和内部人士持仓，资金流向、卖空数据及期权链、波动率和行权概率。

#### 账户查询（`moomoo-mcp-account`）

- 查询真实、模拟和加密货币账户的资金、持仓、订单和成交记录。
- 不执行、修改、取消或确认订单。
- 支持港股、美股、A 股、新加坡、日本、加拿大、期货和期权等市场。

### 支持的市场

港股（HK）、美股（US）、沪深 A 股（SH / SZ）、新加坡（SG）、日本（JP）、加拿大（CA）、澳大利亚（AU）、马来西亚（MY）和韩国（KR）。具体可用性取决于服务和账户权限。

### 工作原理

1. IDE 或 CLI 启动时扫描对应的市场清单或插件清单。
2. 发现 `moomoo-mcp` 插件，并通过 git 从 `https://github.com/MoomooOpen/moomoo-agent-plugin.git` 获取。
3. 用户在插件目录中安装或启用插件。
4. 安装后加载 MCP 配置，连接 `https://mcp.moomoo.com/partner/mcp` 并加载技能。

### 插件市场配置

- **Claude Code**：`.claude-plugin/marketplace.json` 的 `plugins[].source` 指向仓库 git 地址；通过 `/plugin install` 或 `settings.json` 启用插件。
- **Codex**：`.agents/plugins/marketplace.json` 使用 `source: "git-subdir"` 获取仓库，`path: "./"` 指向仓库根目录，`ref: "main"` 指定分支；`installation: "AVAILABLE"` 允许用户选择安装，`authentication: "ON_INSTALL"` 在安装时触发 OAuth 认证。
- **Cursor**：`.cursor-plugin/marketplace.json` 的 `plugins[].source` 指向仓库 git 地址，`metadata.pluginRoot: "."` 指定仓库根目录为插件根目录。

### 许可证

[MIT](LICENSE)
