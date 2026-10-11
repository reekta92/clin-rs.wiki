> Synced from [docs/INDEX.md](https://github.com/reekta92/clin-rs/blob/feabd58697bd7402e7e6e0114c71acef352405dc/docs/INDEX.md). Edit the source file, not this wiki page.

# clin-rs Documentation

Welcome to clin-rs technical documentation. This index lists all documentation files with brief descriptions.

These documents are also available in the [GitHub Wiki](https://github.com/reekta92/clin-rs/wiki), automatically synced from `main`. Edit repository source files to update the wiki.

For installation, quickstart, and general project info, see the [README.md](Overview).

---

## Core Architecture

- [ARCHITECTURE.md](Architecture) — System architecture: view state machine, event loop, rendering pipeline, data flow, threading model, module map

## Views

- [LIST_VIEW.md](List-View) — Notes list view: Grid/Tree layout, note format chooser, preview pane
- [GRAPH_VIEW.md](Graph-View) — Force-directed graph view (graf): node/edge construction, physics simulation, rendering, interaction, viewport, search
- [BACKUP.md](Backup) — Git-based backup dashboard: vault state (staged/unstaged/untracked), history, diff preview, automation settings
- [CANVAS.md](Canvas) — Obsidian-compatible canvas view (pinstar): `.canvas` JSON schema, node types, interaction model, key types
- [DRAW.md](Draw) — Freehand drawing canvas: `.draw` format, tool set, shape types, interaction
- [OUTLINE.md](Outline) — Outline view: nested outline parsing, collapsible subtrees, jump-to-section editor navigation
- [SETUP.md](Setup) — First-run setup wizard: vault selection, layout, feature presets, appearance, and keybinds with live preview
- [HELP.md](Help) — Help view: 3-pane layout, up to 8 feature-filtered tabs, keybind index, tips, popup accordion
- [EDITOR.md](Editor) — Editor view: title/body editing and Markdown preview, find popup, soft-wrap, sidebars, wikilink previews, external editor

## Features

- [ENCRYPTION.md](Encryption) — Per-note encryption and its limits: ChaCha20-Poly1305, key management, `.clin` file format, encrypt/decrypt workflow
- [THEME_SYSTEM.md](Theme-System) — Theme system: 19 built-in themes, color derivation, per-color overrides, AppThemeColors
- [COMMAND_PALETTE.md](Command-Palette) — Command palette and Action trait: available actions, registration, how to add new actions
- [TEMPLATES.md](Templates) — Note template system: TOML file format, template variables, CLI usage
- [IMAGE_RENDERING.md](Image-Rendering) — Native image rendering: ratatui-image, sixel/kitty/iTerm protocols, [image] config, cache/worker
- [SUBNOTES.md](Subnotes) — Subnotes: attached notes with parent-dependent encryption, grid tab, virtual tree folder, radial graph, manager popup

## Configuration

- [README.md](Overview) — Quickstart, config example, keybind files, CLI commands
- [CONFIG_REFERENCE.md](Configuration-Reference) — Full configuration reference: all config options, preset keybind files, graf config sections
- [KEYBIND_PRESETS.md](Keybind-Presets) — Keybind presets: Helix, Vim, and Emacs presets and sequence syntax
---

## File Index

```
docs/
├── INDEX.md              ← You are here
├── ARCHITECTURE.md       System overview
├── LIST_VIEW.md          Notes list view
├── GRAPH_VIEW.md         Force-directed graph
├── HELP.md               Help: 3-pane, 8 tabs, keybind index, tips, popup accordion
├── BACKUP.md             Git-based backup dashboard
├── CANVAS.md             Obsidian-compatible canvas
├── DRAW.md               Freehand drawing
├── OUTLINE.md             Outline
├── EDITOR.md             Editor: title/body editing, preview, find, soft-wrap, sidebars, wikilinks
├── SETUP.md              First-run setup wizard
├── ENCRYPTION.md         Per-note encryption and security limits
├── THEME_SYSTEM.md       Theme and color system
├── COMMAND_PALETTE.md    Command palette + Action trait
├── IMAGE_RENDERING.md    Native image rendering, ratatui-image, protocols
├── TEMPLATES.md          Note template system
├── SUBNOTES.md           Subnotes: virtual notes, encryption limits, grid tab, radial graph
├── CONFIG_REFERENCE.md   All config options
├── KEYBIND_PRESETS.md     Keybind presets and sequence syntax
```
