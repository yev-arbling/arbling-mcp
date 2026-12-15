# Arbling Enterprise (`arbling-enterprise`)

Offline-first saved-data workflow skill and optional project-scoped OAuth 2.1 MCP connector (`https://api.arbling.com/api/mcp/enterprise`).

- **Offline-first (zero authentication):** analyze saved `project.yaml`, weekly summaries, and exported audit files locally with zero bundled credentials.
- **Optional live OAuth (`https://api.arbling.com/api/mcp/enterprise`):** authenticate in the browser (PKCE S256) and bind the session to **one explicitly selected project**.

## Included Tools (6 Tools Only)

| Tool | Scope | Purpose |
|---|---|---|
| `enterprise_audit_estimate` | `enterprise:read` | Dry-run preview of planned scope, estimated cost, and remaining daily limit |
| `enterprise_audit_start` | `enterprise:audit` | Start **one** single-order audit for the bound project after explicit operator confirmation of scope and USD cap |
| `enterprise_audit_status` | `enterprise:read` | Read execution status, cost, and report readiness for one order |
| `enterprise_audit_download_pdf` | `enterprise:read` | Download the verified PDF report for a finished or review-held order |
| `enterprise_project_snapshot` | `enterprise:read` | Read-only project snapshot for the consented project |
| `enterprise_project_action_board` | `enterprise:read` | Read-only action board for the consented project |

**Boundaries:** No CRM tools, no batch/CSV dispatch, no automatic customer delivery, no cross-project overrides, and no bundled credentials.

## Install in Claude Code

```bash
claude plugin marketplace add yev-arbling/arbling-mcp
claude plugin install arbling-enterprise@arbling-mcp
```

## Install in OpenAI Codex

```bash
codex plugin marketplace add yev-arbling/arbling-mcp
codex plugin add arbling-enterprise@arbling-mcp
```

## Install in Gemini CLI (`0.71.1+`)

```bash
gemini extensions install https://github.com/yev-arbling/arbling-mcp --path plugins/arbling-enterprise
```

*(Uses browser OAuth 2.1 PKCE S256 against `https://api.arbling.com/api/mcp/enterprise` with zero static keys. Offline saved-data workflow works immediately from `skills/arbling-enterprise/SKILL.md`.)*

## Included Files

- `skills/arbling-enterprise/SKILL.md` — saved-data review workflow and optional OAuth tool guardrails
- `gemini-extension.json` & `GEMINI.md` — Gemini CLI (`0.71.1+`) extension manifest and context instructions
- `examples/project.yaml` — fictional, zero-secret project template
- `examples/weekly.md` — fictional weekly summary template
- `.mcp.json` — optional Streamable HTTP OAuth endpoint (`https://api.arbling.com/api/mcp/enterprise`)

## Links

- Documentation: <https://arbling.com/help/connect-ai-assistant>
- Privacy Policy: <https://arbling.com/privacy>
- Terms of Service: <https://arbling.com/terms>
- Support: `hi@arbling.com`
