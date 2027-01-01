# Arbling

Ask your assistant about your own Arbling audits. Arbling audits what AI assistants tell your buyers: which companies they name and what wins buyers back. This plugin brings your connected site, your audits, their PDF reports, your audit options and your saved blog articles into the chat. All six tools are read-only.

## Try these

- Which site is connected to my Arbling workspace, and is it verified?
- Show me the report of my latest finished audit.
- Show my latest saved blog articles and open the newest one.

## What it connects to

One server: `https://api.arbling.com/api/mcp/account/read`. You sign in with your Arbling account in the browser. The assistant never sees your password. Arbling receives the tool calls and what they ask for, not your whole conversation. The server answers from your own workspace only. The plugin holds no script, no hook and no key.

## If something goes wrong

- The sign-in has ended: type `/mcp` in Claude Code and sign in again.
- The list is empty: this workspace has no audit or no article yet.
- The site asks for a new check: recheck it in the Arbling dashboard.

To end the access at once, write to `hi@arbling.com`.

## Install

In Claude Code:

```text
/plugin install arbling --marketplace yev-arbling/arbling-mcp
```

In OpenAI Codex:

```bash
codex plugin marketplace add yev-arbling/arbling-mcp
codex plugin add arbling@arbling-mcp
```

Help: <https://arbling.com/help/claude-and-chatgpt>. Privacy: <https://arbling.com/privacy>. Terms: <https://arbling.com/terms>. Support: `hi@arbling.com`.
