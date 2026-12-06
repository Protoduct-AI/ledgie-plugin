# Ledgie plugin

Connects your agent to [Ledgie](https://mcp.ledgie.protoductai.com), a household ledger app for iPhone, through Ledgie's hosted MCP server at `https://mcp.ledgie.protoductai.com/mcp`.

This plugin works in Cursor and Grok Bot. It contains one MCP server and one skill (`get-started`). It has no commands, hooks or local code.

## Requirements

- A Ledgie account (the one you use in the Ledgie iPhone app).
- An active Ledgie Pro subscription. Without Pro, `help` and `get_access_status` still work, and every other tool returns a short message saying Pro is required.

## Connect

1. Install the plugin from the marketplace.
2. When the agent first calls Ledgie, a sign-in page opens. Sign in with your Ledgie account and approve access. Ledgie uses OAuth 2.1 with PKCE and dynamic client registration, so there is no API key to paste.
3. To disconnect, remove the plugin.

## Try it

- "How much have I spent this month in Ledgie?"
- "Record ¥1,200 for lunch today in Ledgie."
- "Show my Ledgie entries from this week."

## Tools

| Tool | What it does | Changes data |
|---|---|---|
| `help` | Explain what Ledgie can do and whether Pro is active | No |
| `get_access_status` | Check your subscription status | No |
| `get_ledger_info` | Read the currency, month start day, time zone and today's date | No |
| `get_month_summary` | Read a month's income, spending, categories, budgets and month-end projection | No |
| `list_transactions` | List entries for a date range, shown as a card | No |
| `list_categories` | List available categories | No |
| `get_budgets` | Read the budgets for a month | No |
| `get_recurrings` | Read recurring income and expenses due this month | No |
| `add_transaction` | Record one expense or income entry | Yes |
| `update_transaction` | Change fields of one entry | Yes |
| `delete_transaction` | Permanently delete one entry; the agent asks you to confirm it first | Yes |
| `set_budget` | Set or clear a month's budget, overall or for one category | Yes |
| `add_recurring` | Register a repeating payment or income | Yes |
| `add_category` | Create a new category | Yes |

## Privacy

Ledgie only reads and writes your own ledger. It does not connect to banks or credit cards, does not move money, and does not access your email, files or calendar.

- Privacy policy: https://mcp.ledgie.protoductai.com/privacy
- Terms: https://mcp.ledgie.protoductai.com/terms
- Support: https://mcp.ledgie.protoductai.com/support (support@protoductai.com)

## License

MIT. See [LICENSE](LICENSE). The license covers the files in this repository, not the Ledgie service.
