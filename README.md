# SSI Market Data — Antigravity Plugin

An Antigravity plugin that connects Google Antigravity to the official **SSI MCP server** (`https://mcp.ssi.com.vn/mcp`) and bundles Vietnam equity research guardrails, workflow skills, reference handbooks, and a read-only equity analyst agent.

> **Independent Community Plugin:** This plugin packages configuration and domain workflows for the official public SSI MCP endpoint operated by SSI Securities Corporation. It is not officially affiliated with or endorsed by SSI. All data retrieved is read-only public market data for informational purposes only and is **not investment advice**.

---

## What's Included

| Component | Path | Description |
| --- | --- | --- |
| **MCP Server** | `mcp_config.json` | Connects to `https://mcp.ssi.com.vn/mcp` over Streamable HTTP with automatic OAuth 2.0 PKCE + RFC 7591 Dynamic Client Registration (56 tools, 64 prompts, 9 reference resources). |
| **Always-On Guardrails** | `rules/AGENTS.md` | Enforces SSI MCP date/range conventions (`DD/MM/YYYY`, 730-day lookback cap), `length_report` period rules, decimal vs. multiple scaling, bank/insurer/brokerage zero-field handling, SSI100 FA/TA relative percentile interpretation, and non-advice neutrality. |
| **Custom Agent** | `agents/ssi-equity-analyst.md` | Read-only Vietnam equity research analyst usable as a primary agent (`agy --agent ssi-equity-analyst`) or background subagent. |
| **Skill: Market Data** | `skills/ssi-market-data/` | Intraday/daily quotes, foreign flow, VN-Index/VN30/HNX30 & world indices, top movers, ETF iNAV, covered warrants, bonds, news, corporate actions, bank rates, and FX — plus complete 56-tool & 32-range reference sheets. |
| **Skill: Fundamental Checkup** | `skills/ssi-fundamental-checkup/` | One-page company health checkup, financial statements, earnings quality (`OCF / NPAT`), valuation history, dividends, shareholder structure, and sector-specific reading notes. |
| **Skill: SSI Research (SSI100)** | `skills/ssi-research-ssi100/` | SSI100 stock & sector assessments, FA/TA percentile scores, verbatim commentary & published recommendations, peer rankings, and FA-vs-TA divergence screens. |
| **Skill: Stock Comparison** | `skills/ssi-stock-comparison/` | Apples-to-apples multi-ticker and ICB peer comparisons across valuation, profitability, leverage, liquidity, price return, and SSI100 ratings. |

---

## Prerequisites

- A valid **SSI account** (used to sign in via OAuth 2.0 at `accounts.ssi.com.vn`).
- **Scope**: SSI MCP requests **read-only public market data** access only (`market-data:read`). It does not access your account balance, holdings, or order execution. Never enter your SSI password anywhere except SSI's official sign-in page during OAuth redirection.

---

## Installation

### Option 1 — Antigravity CLI (Recommended)

Install directly from GitHub:

```bash
agy plugin install https://github.com/haovp280901/ssi-mcp-plugin
```

Verify installation and strict manifest validation:

```bash
agy plugin list
```

### Option 2 — Manual Install (Antigravity App, CLI, or IDE)

- **Global (all projects):** Clone into `~/.gemini/config/plugins/ssi-mcp`:

  ```bash
  git clone https://github.com/haovp280901/ssi-mcp-plugin.git ~/.gemini/config/plugins/ssi-mcp
  ```

- **Workspace-only (single repository):** Clone into `.agents/plugins/ssi-mcp` at your project root:

  ```bash
  git clone https://github.com/haovp280901/ssi-mcp-plugin.git .agents/plugins/ssi-mcp
  ```

### Authenticating with SSI (OAuth 2.0)

`https://mcp.ssi.com.vn/mcp` advertises RFC 9728 Protected Resource Metadata (`/.well-known/oauth-protected-resource`) and RFC 8414 Authorization Server Metadata with RFC 7591 Dynamic Client Registration (`registration_endpoint`) and PKCE (`S256`), so no manual Client ID or API key is required.

- **Antigravity App**: Open **Plugins > Installed** (switch **Settings > General > Interface Layout** to **Software Engineering** if MCP Servers are hidden), locate **SSI Market Data** (or `ssi-mcp_ssi`), and click **Authenticate** to sign in with your SSI account.
- **Antigravity CLI**: Run `/mcp`, select `ssi-mcp_ssi`, and choose **Authenticate**.

> **Note on Remote Agents:** Antigravity Remote Agents only load supported Marketplace plugins and do not carry over local-only plugins that require interactive browser OAuth sign-in. Use this plugin in **Antigravity App**, **Antigravity CLI**, or **Antigravity IDE** (or connect it on your local machine with Remote Control).

---

## Quick Usage Examples

Invoke any skill directly with `/` or ask in natural language (Vietnamese or English):

- `/ssi-fundamental-checkup` — *"Analyze FPT's latest financial health, valuation ratios, and cash flow quality"*
- `/ssi-research-ssi100` — *"What is SSI Research's current outlook and FA/TA score breakdown for VCB and the banking sector?"*
- `/ssi-stock-comparison` — *"Compare HPG and HSG on P/E, P/B, ROE, leverage, and 6-month price return"*
- `/ssi-market-data` — *"Show VN-Index performance over the past 6 months and top 10 HOSE gainers this week"*
- **Dedicated analyst session (CLI):**

  ```bash
  agy --agent ssi-equity-analyst
  ```

---

## Local Validation

If you fork or customize this plugin, validate it locally before publishing or reinstalling:

```bash
agy plugin validate --strict .
```

---

## References & License

- Official SSI MCP Documentation: <https://mcp.ssi.com.vn/docs/>
- Antigravity Build Plugins Guide: <https://antigravity.google/docs/build-plugins/>
- License: [MIT](LICENSE)
