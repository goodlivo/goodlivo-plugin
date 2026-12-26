# Goodlivo plugin

Use [Goodlivo](https://goodlivo.app) from your AI assistant. Find used items for sale in the United States, compare prices, and prepare listings and wanted posts.

> Find a writing desk under $100 near Boston.

> Help me sell my road bike. It's two years old, and I want $350.

> Post that I'm looking for a standing desk, up to $150.

No account or API key is needed. Your assistant prepares posts, and you check and post them in the Goodlivo app for iPhone, which is coming soon to the App Store.

## Install

**Claude** (claude.ai or the desktop app): open **Customize > Plugins > Add > Add marketplace > Add from a repository**, enter `goodlivo/goodlivo-plugin`, and install Goodlivo. ("Marketplace" is Claude's name for a list of plugins.)

**Claude Code**

```bash
claude plugin marketplace add goodlivo/goodlivo-plugin
claude plugin install goodlivo@goodlivo
```

**Codex and the ChatGPT desktop app**

```bash
codex plugin marketplace add goodlivo/goodlivo-plugin
codex plugin add goodlivo@goodlivo
```

**Antigravity CLI**

```bash
agy plugin install https://github.com/goodlivo/goodlivo-plugin
```

**Gemini CLI**

```bash
gemini extensions install https://github.com/goodlivo/goodlivo-plugin
```

**Anything else:** add the MCP server `https://goodlivo.app/mcp` with Streamable HTTP and no authentication. Steps for each assistant are at [goodlivo.app/ai](https://goodlivo.app/ai).

## What's inside

- The Goodlivo MCP server: `search_items`, `get_item`, `prepare_listing` and `prepare_wanted_post`. [Reference](https://goodlivo.app/developers)
- A skill that teaches your assistant to search well and prepare posts carefully.

## Privacy

Your assistant sends Goodlivo what it needs to search or to fill in a post: your search words, a location if you give one, and the text of the draft. Anyone with a draft's link can read it. Your assistant can't see your Goodlivo account, chats or orders. See the [Privacy Policy](https://goodlivo.app/privacy).

Questions? Write to hello@goodlivo.app.
