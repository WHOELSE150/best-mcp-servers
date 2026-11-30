# Unlimited Paper Design MCP

> A live design canvas your agent can actually work in.

## What it is

**Unlimited Paper Design MCP** connects your agent to Paper, a professional design tool. It can read designs, create/edit UI with HTML/CSS-like writes, manage tokens, export, and screenshot.

## Best for

- Rapid UI ideation and layout generation
- Editing existing Paper designs
- Building design systems/tokens
- Exporting assets/screenshots
- Turning rough briefs into structured visual drafts

## Setup

This MCP is typically exposed as a local/remote endpoint by Paper:

```json
{
  "unlimited-paper-design": {
    "type": "remote",
    "url": "http://127.0.0.1:29980/mcp",
    "oauth": false,
    "timeout": 600000
  }
}
```

> Endpoint/port may differ based on your Paper setup.

## Key capabilities

| Capability | Tools/examples | When to use |
|---|---|---|
| **Read context** | `get_basic_info`, `get_selection`, `get_screenshot` | Before making changes |
| **Create UI** | `write_html` | Build screens/components incrementally |
| **Edit UI** | `update_styles`, `set_text_content`, `duplicate_nodes` | Fast iteration without full rewrites |
| **Design tokens** | `get_tokens`, `create_tokens`, `set_tokens` | Consistent systems |
| **Export/review** | `export`, `get_screenshot` | Handoff and visual QA |
| **Structure control** | `rename_nodes`, `delete_nodes`, `open_file` | Keep files clean |

## Power prompts

```text
Look at the current Paper selection and improve the hero section: better spacing, clearer type hierarchy, and stronger CTA. Keep the existing brand feel.
```

```text
Create a dashboard screen in Paper. Use design tokens for color/spacing/type. Build it incrementally and screenshot when done.
```

```text
Audit this design for layout consistency: spacing, alignment, type scale, and component reuse. Propose fixes, then apply them.
```

## Working style that gets good results

- **Start by reading:** `get_basic_info` / `get_selection`.
- **Work incrementally:** small `write_html` chunks.
- **Reuse:** duplicate/update instead of rebuilding.
- **Use tokens:** consistent design system beats random hex values.
- **Screenshot after meaningful changes:** visual QA catches what code-like edits miss.

## Gotchas

- **Don't mass-generate blindly.** Incremental edits are easier to review.
- **Name layers.** Future-you (and your agent) will thank you.
- **Check selection/context.** Editing the wrong node is a classic.
- **Endpoint must be running.** If Paper MCP isn't up, the tools won't connect.