# Arbling Official MCP Plugins (`arbling-mcp`)

Official native plugin marketplace for **Claude Code** and **OpenAI Codex**, connecting to your Arbling workspace over streamable HTTP + OAuth (PKCE S256 / CIMD) with zero manual JSON config.

## Included Plugins

| Plugin | Endpoint | Auth | What it does |
|---|---|---|---|
| `arbling` | `https://api.arbling.com/api/mcp/account` | Browser OAuth (or `account:read` key) | Read your connected site, AI visibility audits, finished PDF reports, audit options, and saved blog articles |
| `arbling-blog` | `https://api.arbling.com/api/mcp/blog` | Browser OAuth (or `blog:read` / `blog:write` key) | Run 7-question blog setup, pull buyer topics from Google Search Console, order articles from your workspace allowance, approve revisions, and create WordPress drafts |
| `arbling-beacon` | `https://api.arbling.com/mcp/beacon` | `ARBLING_BEACON_READ` env var | Read AI shopping agents, AI referrals, verified crawlers, blog traffic, and AI-touched deals |
| `arbling-enterprise` | `https://api.arbling.com/api/mcp/enterprise` | Offline-first (`$0.00`) + optional staff Browser OAuth (`enterprise:read` / step-up `enterprise:audit`) | Offline-first operator skill (`SKILL.md` + `examples/`) and project-scoped staff OAuth connector for single-order audits and read-only Shortlist & Demand Signals snapshots |

---

## Install in Claude Code (Native Plugin Marketplace)

```bash
claude plugin marketplace add yev-arbling/arbling-mcp
claude plugin install arbling@arbling-mcp
claude plugin install arbling-blog@arbling-mcp
claude plugin install arbling-enterprise@arbling-mcp
```

*(Inside an interactive Claude Code session, you can also run `/plugin marketplace add yev-arbling/arbling-mcp` and `/plugin install arbling-blog@arbling-mcp`.)*

---

## Install in OpenAI Codex (Native Plugin Marketplace)

```bash
codex plugin marketplace add yev-arbling/arbling-mcp
codex plugin add arbling@arbling-mcp
codex plugin add arbling-blog@arbling-mcp
codex plugin add arbling-enterprise@arbling-mcp
```

---

## Install in Gemini CLI (`0.71.1+`)

```bash
gemini extensions install https://github.com/yev-arbling/arbling-gemini-extension
gemini extensions install https://github.com/yev-arbling/arbling-blog-gemini-extension
gemini extensions install https://github.com/yev-arbling/arbling-mcp --path plugins/arbling-enterprise
```

- Documentation: <https://arbling.com/help/connect-ai-assistant> & <https://arbling.com/help/claude-and-chatgpt>
- Privacy Policy: <https://arbling.com/privacy>
- Terms of Service: <https://arbling.com/terms>
- Support: `hi@arbling.com`
