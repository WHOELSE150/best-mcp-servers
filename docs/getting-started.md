# Getting Started with MCP

## What is MCP?

**MCP (Model Context Protocol)** lets an AI agent connect to external tools and data sources through a standard interface. Instead of guessing, the agent can call real tools: query a database, inspect a design, analyze a website, run workflows.

## The mental model

| Without MCP | With MCP |
|---|---|
| Agent guesses based on text | Agent uses real tools |
| "I think your table looks like..." | "I inspected your table schema and found..." |
| Manual copy/paste context | Direct structured access |
| One-shot answers | Tool-driven workflows |

## Setup checklist

1. **Pick the MCP** you need.
2. **Install or connect** it (local command or remote URL).
3. **Add config** to your client.
4. **Restart/reload** the client so it discovers tools.
5. **Test with a small prompt** before a big task.
6. **Lock down secrets** — env vars, placeholders, never commit credentials.

## Config basics

See [`../configs/opencode.example.json`](../configs/opencode.example.json) for a redacted example.

Typical fields:

- `type`: `local` or `remote`
- `command`: for local MCP servers
- `url`: for remote MCP servers
- `environment`: env vars (keep secrets local)
- `timeout`: startup/catalog/execution limits

## Security rules

- **Never commit secrets.** API keys, tokens, cookies, project refs — keep them out of git.
- **Use least privilege.** Only enable features/scopes you need.
- **Review remote MCPs.** You're giving an agent access to a tool; trust matters.
- **Redact examples.** Public docs should use placeholders like `<YOUR_PROJECT_REF>`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| MCP not showing up | Config not loaded / bad JSON | Validate config, restart client |
| Tools not discovered | Server didn't start or timed out | Check command/url, increase startup timeout |
| Auth errors | Missing/expired credentials | Refresh token/cookies/env vars |
| Slow or hanging calls | Heavy operation or low timeout | Narrow the request, raise execution timeout |
| Wrong project/data | Misconfigured endpoint/project ref | Verify config target before running |

## Next

Read [Getting the Best Out of MCP](./getting-the-best-out-of-mcp.md) for workflows and prompting patterns.
