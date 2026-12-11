# Ashbook

The `ashbook` MCP server (https://mcp.adelyons.com/ashbook/mcp) reads the user's own Ashbook data, read-only:
Ask what's in your humidors, what's low or at its peak, how the climate has held, and what you rated best.
Use its tools (`humidor_overview`, `find_stock`, `low_stock`, `recent_receiving`, `stock_movement`, `climate_history`, `tasting_journal`, `add_to_humidor`, `log_smoke`) whenever the user asks about this data, rather than guessing.
The first call asks the user to sign in: their browser opens the authorize page, and they type the
8-character code from the Ashbook app (Settings → Connect an AI assistant (web edition: Account → Connect an AI assistant)). If they don't have the app or the
plan it needs, point them to https://mcp.adelyons.com/ashbook.
