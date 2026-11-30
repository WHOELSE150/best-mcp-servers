# Getting the Best Out of MCP

## 1) Start with intent, not tools

Don't say "use Supabase MCP." Say what you want done.

**Better prompt pattern:**

```text
Goal: ...
Context: ...
Constraints: ...
Output: ...
```

Example:

```text
Goal: Find why user signup fails in production.
Context: Supabase project, auth + profiles table, error started today.
Constraints: Don't change schema yet; propose fixes first.
Output: Root-cause hypothesis, evidence, and exact SQL/migration if needed.
```

## 2) Give the agent the right scope

MCP tools can do a lot. Narrow the blast radius.

- Name the table/page/component/project area.
- Specify environment (dev/staging/prod).
- Say whether it should **inspect only** or **make changes**.
- Ask for a plan before destructive actions.

## 3) Chain MCPs for real workflows

The real power shows up when you combine them.

### Design research → implementation
1. Use **PicassoWeb** to extract tokens/components/motion from a reference site.
2. Use **Unlimited Paper Design** to draft or refine the UI.
3. Implement in code.

### Product UI → backend
1. Design screen in **Paper**.
2. Define data needs.
3. Use **Supabase** to inspect/create schema, RLS, functions.

### Bug hunt
1. Reproduce UI issue (browser/design context).
2. Check backend logs/schema/auth with **Supabase**.
3. Fix, then verify.

## 4) Ask for evidence, not vibes

Make the agent prove it used the tools well.

- "Show the table schema you found."
- "List the exact CSS variables extracted."
- "Screenshot/export the result."
- "Give the SQL you plan to run before applying it."

## 5) Use "inspect → plan → act → verify"

This pattern prevents most MCP disasters.

| Phase | What to ask | Why |
|---|---|---|
| **Inspect** | "Read/check/analyze first" | Avoids wrong assumptions |
| **Plan** | "Propose changes before applying" | Catches risky moves |
| **Act** | "Apply only the approved change" | Controlled execution |
| **Verify** | "Test, screenshot, query, or diff" | Confirms it actually worked |

## 6) Know when NOT to use an MCP

| Situation | Better choice |
|---|---|
| Simple local file edit | Direct code edit |
| You already know the exact small change | Just do it |
| MCP server unavailable/slow | Fallback tool or manual path |
| Sensitive production change without review | Inspect/plan first, human approval |

## 7) Prompt templates

### Supabase
```text
Inspect my Supabase schema for <area>. Identify problems, risks, and missing RLS/policies. 
Do not apply changes yet. Return findings and proposed SQL.
```

### PicassoWeb
```text
Analyze <url>. Extract design tokens, typography, key components, and motion patterns.
Summarize what makes the design work and what I should reuse.
```

### Paper Design
```text
Create a <screen/component> in Paper. Use consistent spacing, type scale, and reusable components.
After creating it, take a screenshot and list what to refine.
```

## 8) Common gotchas

- **Too vague:** MCP has tools, not mind-reading.
- **Too broad:** "Fix everything" causes noisy/wrong actions.
- **No verification:** Always ask for proof.
- **Secret leakage:** Never paste tokens/keys into prompts or public configs.
- **Wrong target:** Double-check project refs, URLs, environments.