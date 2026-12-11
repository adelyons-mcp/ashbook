# Ashbook: Gemini CLI extension

Ask what's in your humidors, what's low or at its peak, how the climate has held, and what you rated best.

Ask Gemini CLI about your own [Ashbook](https://mcp.adelyons.com/ashbook) data. Read-only: it can't change anything in
the app. By [Adelyons](https://adelyons.com/).

## Install

```bash
gemini extensions install https://github.com/adelyons-mcp/ashbook
```

## Connect

1. In the Ashbook app, open **Settings → Connect an AI assistant (web edition: Account → Connect an AI assistant)** and tap Connect. You get an 8-character
   code that works once, for ten minutes.
2. In Gemini CLI, run `/mcp auth ashbook`. Your browser opens the authorize page; type the code.
3. Ask in plain words. Tools: `humidor_overview`, `find_stock`, `low_stock`, `recent_receiving`, `stock_movement`, `climate_history`, `tasting_journal`, `add_to_humidor`, `log_smoke`.

Disconnect any time from the same screen in the app. Some apps include this with their paid plan
or Pro; the app's Connect screen says so.

## Other assistants

The same server works in Claude, ChatGPT, the Gemini app and any MCP client: `https://mcp.adelyons.com/ashbook/mcp`.
Step-by-step setup: https://mcp.adelyons.com/ashbook#setup

## Privacy

Read-only access to your own data, only while a connection exists. The server keeps counts and
timings only, never your questions or the answers. Privacy policy: https://adelyons.com/privacy.html
· Support: dev@adelyons.com
