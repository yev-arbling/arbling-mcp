# Arbling Enterprise (`arbling-enterprise`)

Staff-scoped Arbling Enterprise connector over streamable HTTP + OAuth 2.1 (`PKCE S256` / `CIMD`), bound to one explicitly consented project scope:
- Read-only `enterprise_project_snapshot` and `enterprise_project_action_board` for Pre-Purchase Shortlist & Demand Signals, weekly calibration, and Stage-3 Action Boards;
- Single-order staff audit tools (`enterprise_audit_estimate` before `enterprise_audit_start` with explicit `confirm_budget_usd` and `idempotency_key`, plus status and PDF report readback).

> Access requires an authorized Arbling staff account (`enterprise:read` / `enterprise:audit` OAuth consent).

## One-Step Install in Claude Code

```text
/plugin install arbling-enterprise --marketplace yev-arbling/arbling-mcp
```

Or from your terminal:

```bash
claude plugin marketplace add yev-arbling/arbling-mcp
claude plugin install arbling-enterprise@arbling-mcp
```

## Install in OpenAI Codex

```bash
codex plugin marketplace add yev-arbling/arbling-mcp
codex plugin add arbling-enterprise@arbling-mcp
```

## Links

- Arbling Enterprise: <https://arbling.com/enterprise>
- Documentation: <https://arbling.com/help/connect-ai-assistant>
- Privacy Policy: <https://arbling.com/privacy>
- Terms of Service: <https://arbling.com/terms>
- Support: `hi@arbling.com`
