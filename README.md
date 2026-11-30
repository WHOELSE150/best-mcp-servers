<div align="center">

# best-mcp-servers

**A curated field guide to the MCP servers that actually move the needle.**

[![MCP Servers](https://img.shields.io/badge/MCP%20servers-3-0b7285?style=for-the-badge)](#the-lineup)
[![Focus](https://img.shields.io/badge/focus-practical%20workflows-343a40?style=for-the-badge)](#how-to-get-the-best-out-of-them)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-1f6feb?style=for-the-badge)](#quick-setup)
[![License](https://img.shields.io/badge/license-MIT-2da44e?style=for-the-badge)](./LICENSE)

<br/>

*Analyze. Design. Build. Debug. Ship.*

![best-mcp-servers](assets/hero.svg)

</div>

---

## Why this repo

Most MCP lists are just link dumps. This one is a **working playbook**:

- what each MCP is good at
- when to use it (and when not to)
- high-leverage prompts/workflows
- setup examples with secrets redacted
- gotchas that waste time

## The lineup

| MCP | Superpower | Best for | Type |
|:----|:-----------|:---------|:-----|
| [`picassoweb`](./servers/picassoweb.md) | Design-system extraction from real websites | Cloning UI patterns, extracting tokens, motion/assets audits | Local |
| [`supabase`](./servers/supabase.md) | Backend control plane for Supabase projects | DB schema, SQL, auth, functions, debugging, branches | Remote |
| [`unlimited-paper-design`](./servers/unlimited-paper-design.md) | Live design canvas via MCP | UI generation, editing, design tokens, exports | Remote/local endpoint |

## Quick setup

1. Install/enable the MCP server you want.
2. Add it to your MCP client config.
3. Restart/reload your client.
4. Verify tools are discoverable.
5. Start with a small, specific task.

Example config: [`configs/opencode.example.json`](./configs/opencode.example.json)

> **Security:** Never commit API keys, project refs, tokens, or cookies. Use placeholders in shared configs.

## How to get the best out of them

### The golden rule

> MCPs are strongest when you give them a **clear goal, context, and constraint**.

Bad: *"use supabase"*
Good: *"Inspect the `profiles` table schema, find missing RLS policies for user-owned rows, and propose the exact SQL migration."*

### Power workflows

| Workflow | MCP combo | What you get |
|---|---|---|
| **Design → Code** | `unlimited-paper-design` → your editor | Visual direction turned into implementable UI |
| **Site → Design System** | `picassoweb` | Tokens, components, motion, assets extracted from live sites |
| **Backend build** | `supabase` | Schema, queries, functions, debugging, branch workflows |
| **Replica QA** | `picassoweb` | Perceptual diff and region-level mismatch attribution |
| **Full product loop** | `picassoweb` + `unlimited-paper-design` + `supabase` | Research, design, build, and debug with real tools |

## Deep dives

- [Getting Started](./docs/getting-started.md)
- [Getting the Best Out of MCP](./docs/getting-the-best-out-of-mcp.md)
- [PicassoWeb guide](./servers/picassoweb.md)
- [Supabase guide](./servers/supabase.md)
- [Unlimited Paper Design guide](./servers/unlimited-paper-design.md)

## Repo layout

```text
best-mcp-servers/
├── configs/
│   └── opencode.example.json
├── docs/
│   ├── getting-started.md
│   └── getting-the-best-out-of-mcp.md
├── servers/
│   ├── picassoweb.md
│   ├── supabase.md
│   └── unlimited-paper-design.md
├── .gitignore
├── LICENSE
└── README.md
```

## Contributing

Got a killer MCP workflow, prompt pattern, or gotcha? Open a PR. Keep it practical, tested, and secret-free.

## License

[MIT](./LICENSE)
