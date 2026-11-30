# Supabase MCP

> Your backend, inspectable and actionable from inside the agent workflow.

## What it is

**Supabase MCP** connects your agent to Supabase project capabilities: database, docs, account, debugging, development, functions, branching, and more.

## Best for

- Inspecting schema, tables, RLS, policies
- Writing/reviewing SQL migrations
- Debugging auth, queries, functions, logs
- Managing development branches
- Looking up Supabase docs while building

## Setup

Remote MCP with your project ref (redact in public repos):

```json
{
  "supabase": {
    "type": "remote",
    "url": "https://mcp.supabase.com/mcp?project_ref=<YOUR_PROJECT_REF>&features=docs,account,database,debugging,development,functions,branching,feedback,notebooks"
  }
}
```

> **Do not commit your real `project_ref` or tokens.**

## Key capabilities

| Area | What it helps with | Example use |
|---|---|---|
| **Database** | Inspect tables/schemas, run SQL workflows, understand structure | "Show schema for `profiles` and related foreign keys" |
| **Debugging** | Advisors/issues, logs, troubleshooting | "Check security advisors and propose remediations" |
| **Development** | Migrations, project development flow | "Draft a migration for adding `team_id` with RLS" |
| **Functions** | Edge Functions listing/inspection | "List edge functions and inspect the auth webhook" |
| **Branching** | Dev branches for safer changes | "Create a dev branch before applying migration" |
| **Docs** | Supabase documentation lookup | "Find the right RLS pattern for user-owned rows" |
| **Notebooks** | Saved investigation dashboards/SQL notebooks | "Create a notebook for this incident" |

## Power prompts

```text
Inspect the database schema related to user onboarding. Find missing indexes, foreign keys, and RLS gaps. Don't change anything yet; return a report and proposed SQL.
```

```text
Debug why inserts into `projects` fail for authenticated users. Check RLS policies, table grants, and recent logs. Explain the root cause with evidence.
```

```text
Create a development branch, apply this migration there first, verify the query works, then tell me what changed.
```

```text
Review this edge function for auth, error handling, and secrets usage. Suggest hardening changes.
```

## Safe workflow

1. **Inspect** - schema, advisors, logs, current state.
2. **Plan** - propose SQL/migration/policy changes.
3. **Branch/test** - use dev branch when possible.
4. **Apply** - only after review.
5. **Verify** - query, logs, advisors, app behavior.

## Gotchas

- **Project ref is sensitive-ish.** Treat as private config; don't publish it.
- **RLS mistakes hurt.** Always test policies with expected roles.
- **Production data is real data.** Prefer branches/dev environments.
- **Destructive SQL is forever-ish.** Ask for dry-run/plan before `DROP`, `DELETE`, `ALTER`.
- **Cost awareness.** Branches/compute may incur charges depending on plan/setup.