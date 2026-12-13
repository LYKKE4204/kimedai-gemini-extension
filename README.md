# kimedai extension for Gemini CLI

Connects Gemini CLI to [kimedai](https://kimedai.com), a decision ledger for AI teams (MCP server: `https://mcp.kimedai.com/api/mcp`).

## Install

```
gemini extensions install https://github.com/LYKKE4204/kimedai-gemini-extension
```

On first use, run `/mcp auth kimedai` and sign in with your browser.

## What it does

- Reads the ledger at the start of a conversation (`get_ledger`).
- Checks rejected ideas before proposing (`check_rejected`).
- Records decisions, rejected options, facts and pending questions (`add_decision`, `add_rejected`, `add_fact`, `add_wait`).
- Writes a handoff at the end (`handoff`).

Setup guide: https://mcp.kimedai.com/en/setup

---

# kimedai Gemini CLI 拡張

決定・却下案・返事待ちをチームのAI全員で共有する決定台帳 kimedai に Gemini CLI をつなぎます。導入は上のコマンド、初回は `/mcp auth kimedai` でサインインします。
