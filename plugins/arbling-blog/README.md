# Arbling Blog

Your Arbling blog, in the chat. See where the blog setup stands, how your starter articles progress, which buyer questions come from your Google searches, and read a starter article that is ready. Signed in from Claude, the five tools are read-only.

## Try these

- Where does my Arbling blog setup stand, and which question is open?
- Which buyer questions from my Google searches can become articles?
- Open my first starter article that is ready and show me the full text.

## What it connects to

One server: `https://api.arbling.com/api/mcp/blog`. You sign in with your Arbling account in the browser. The server answers from your own workspace only: setup answers, topics, search figures and article texts. Arbling receives the tool calls and what they ask for, not your whole conversation. The plugin holds no script, no hook and no key.

## If something goes wrong

- No answer about a setup: the blog has to be included in your workspace, and its setup opened in the Arbling dashboard.
- No search topics: connect Google Search Console in the dashboard and import your queries.
- The sign-in has ended: type `/mcp` in Claude Code and sign in again.

Your list of all saved articles is in the `arbling` plugin. You order, approve and publish articles in the [Arbling dashboard](https://arbling.com/app/articles).

## Install

In Claude Code:

```text
/plugin install arbling-blog --marketplace yev-arbling/arbling-mcp
```

In OpenAI Codex:

```bash
codex plugin marketplace add yev-arbling/arbling-mcp
codex plugin add arbling-blog@arbling-mcp
```

Help: <https://arbling.com/help/claude-and-chatgpt>. Privacy: <https://arbling.com/privacy>. Terms: <https://arbling.com/terms>. Support: `hi@arbling.com`.
