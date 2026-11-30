# PicassoWeb MCP

> Turn live websites into design intelligence.

## What it is

**PicassoWeb** is a local MCP server that opens websites in Chromium and extracts practical design data: tokens, components, motion, assets, screenshots, and even replica diffs.

## Best for

- Studying a reference site's design system
- Extracting colors, typography, spacing, variables
- Capturing animations and interactions that static scraping misses
- Downloading real assets for a replica/mockup workflow
- Comparing an original vs your replica with perceptual diff

## Setup

Local MCP (Node.js required):

```json
{
  "picassoweb": {
    "type": "local",
    "command": ["node", "/path/to/node_modules/picassoweb/dist/index.js"]
  }
}
```

## Key capabilities

| Tool | What it does | When to use |
|---|---|---|
| `analyze_site` | Extracts palette, typography, CSS vars, spacing/radius/shadows, component families | First pass on any reference site |
| `analyze_html` | Same analysis for supplied HTML/CSS | Offline/generated markup |
| `capture_screenshot` | Viewport/full-page/element screenshots | Visual proof, quick inspection |
| `capture_interactions` | Opens menus/modals/tabs/accordions and captures revealed UI | Hidden states you can't see statically |
| `capture_motion` | Frame strip + WAAPI inventory + transform/opacity curves | Real motion, including JS-driven animation |
| `extract_animations` | Static motion census: keyframes, timings, transitions | Replication-ready animation spec |
| `extract_assets` | Downloads images, SVGs, fonts, video, favicon with manifest | Reuse real assets in a replica |
| `clone_section` | Self-contained HTML/CSS/assets/screenshot for one section | Steal... I mean, study a section cleanly |
| `crawl_site` | Multi-page crawl, merged design system, shared vs unique tokens | Understanding a whole site, not one page |
| `compare_replica` | Perceptual diff + region/style attribution | QA your implementation against reference |

## Power prompts

```text
Analyze https://example.com. Give me the design tokens, typography scale, main components, and what makes the layout feel polished.
```

```text
Crawl https://example.com starting at the homepage. Identify shared design tokens across pages and which pages are worth replicating individually.
```

```text
Capture interactions and motion on https://example.com. I need to understand menus, hovers, scroll reveals, and animation timing.
```

```text
Compare my replica at http://localhost:3000 against https://example.com. Show worst mismatched regions and what styles differ.
```

## Gotchas

- **Dynamic sites change.** Capture/screenshot at the same viewport when comparing.
- **Motion can be heavy.** Ask for specific sections or triggers if a page is complex.
- **Assets have licenses.** Extracting assets for study is fine; reusing them commercially may not be.
- **Auth/paywalled pages** may need special handling or won't be accessible.