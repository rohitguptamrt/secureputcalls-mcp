<p align="center"><img src="logo.png" alt="SecurePutCalls" width="120" /></p>

# SecurePutCalls MCP Server for Portfolio Management 

Wheel strategy research for options income traders, inside Claude, ChatGPT, Cursor, VS Code and any other MCP client. Find cash-secured put and covered call candidates, check a ticker's risk before selling, read today's conditions for selling options, and analyze any short put or covered call (even one at your broker) with roll candidates.

**Read-only.** SecurePutCalls never places trades. Educational information, not investment advice.

- **Server URL:** `https://secureputcalls.com/mcp` (Streamable HTTP)
- **Sign-in:** OAuth 2.0 with your SecurePutCalls account (free plan available). No API key or setup needed.
- **Website:** [https://secureputcalls.com/claude-connector](https://secureputcalls.com/claude-connector?utm_source=github)
- **Server card:** https://secureputcalls.com/.well-known/mcp/server-card.json

## Tools

| Tool | What it returns |
|---|---|
| `get_wheel_candidates` | Cash-secured puts and covered calls from the Wheel Screener's weekday scan (about 3:30 PM ET), with cushion, capital required, return, delta, liquidity, a 0-100 wheel score and earnings before expiry. Filter by capital, days to expiry, sector, score or "no earnings before expiry" (Premium and Pro). |
| `get_symbol_risk` | One ticker's best puts and covered calls from the Wheel Screener, with earnings before expiry and tail-risk scores, plus liquidity and squeeze metrics during market hours. |
| `get_market_conditions` | Today's conditions for selling options: a favorable, caution or avoid verdict from SPY implied volatility, term structure, the expected weekly move and the put/call ratio. Conditions, not forecasts. |
| `analyze_option_position` | Any short put or covered call you describe, even one at your broker: cushion, cost to close, delta, profit captured, earnings before expiry, a take-profit / let-expire / roll read, and roll candidates that never move to a riskier strike. |
| `get_roll_suggestions` | Your tracked puts and covered calls that expire soon, each with the same read and its best roll candidates (Premium and Pro). |
| `get_my_positions` | Your tracked positions with risk calculated when you ask: current price, days to expiry, cushion to the strike, a risk level and earnings before expiry.|
| `get_weekly_picks` | Your Weekly Picks paper trades, with results for closed weeks and how each result was valued. |

## Plans

| Plan | Daily tool calls | Notes |
|---|---|---|
| Free | 20 | Top 5 candidates (filters on Premium and Pro), 3 Weekly Picks, position analysis |
| Premium | 100 | Full screener filters, roll suggestions |
| Pro | Unlimited | Everything in Premium, with no daily limit |

New accounts get a 7-day trial of Premium. See https://secureputcalls.com/pricing.

## Connect

**Claude (claude.ai / Desktop):** Settings → Connectors → find **SecurePutCalls** in the directory, or *Add custom connector* with `https://secureputcalls.com/mcp`. Optional: under the connector's **Permissions**, set **Read-only tools** to **Always allow** so Claude doesn't ask before each lookup.

**Claude Code:**
```bash
claude mcp add --transport http securePutCalls https://secureputcalls.com/mcp
```

**Cursor / Windsurf / VS Code / Cline (mcp.json):**
```json
{
  "mcpServers": {
    "securePutCalls": { "url": "https://secureputcalls.com/mcp" }
  }
}
```
Your client opens a browser window to sign in the first time.

**ChatGPT, Le Chat, Perplexity and other clients:** add a custom MCP connector with the URL above.

## Try asking

- "Which cash-secured puts expiring next week have no earnings before expiry?"
- "Check the risk on NVDA before I sell a put."
- "I sold an AAPL 230 put expiring Jan 15 for $2.40. Should I take profit, let it expire or roll?"
- "Is this a good week to sell puts?"

## Support

- Docs: https://secureputcalls.com/claude-connector?utm_source=github
- Contact form: https://secureputcalls.com/contact
- Privacy: https://secureputcalls.com/privacy

## License

The files in this repository are MIT licensed (see [LICENSE](LICENSE)). The SecurePutCalls
name and logo are trademarks of SecurePutCalls LLC and aren't covered by that license; use of
the hosted service is governed by the [Terms of Service](https://secureputcalls.com/terms).
