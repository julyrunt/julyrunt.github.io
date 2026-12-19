# Scrollbars

Sets what the garden's scrollbars do — hidden by default, shown on hover, or always visible.

A plugin for [Digital Garden](https://github.com/oleeskild/digitalgarden) sites.

![screenshot](screenshot.gif)

## What it does

- Sets the scrollbar state for the file tree, table of contents, sidebar, backlinks and search panels.
- The right column — local graph, table of contents and backlinks — scrolls on one bar instead of three.

## Install

Paste this repo's URL into **Settings → Digital Garden → Plugins → Install from GitHub** in Obsidian, or copy this folder into `src/plugins/scrollbars/` in your garden repo.

## Settings

| Key | Setting | Default |
| --- | --- | --- |
| `visibility` | When to show scrollbars: `hidden`, `hover`, `always` | `hidden` |

`hidden` draws no scrollbar. `hover` shows it while the pointer is inside the pane. `always` keeps it visible. Scrolling is unaffected in all three.

## Per-note opt-out

```yaml
---
dgNoScrollbars: true
---
```

## License

MIT, see [LICENSE](LICENSE).
