> Synced from [docs/INDEX.md](https://github.com/reekta92/clin-rs/blob/24d84e1da4d9e05533f4cdbcbc53b3fe1fd3d5de/docs/INDEX.md). Edit the source file, not this wiki page.

# clin-rs Documentation

Welcome to clin-rs technical documentation. This index lists all documentation files with brief descriptions.

These documents are also available in the [GitHub Wiki](https://github.com/reekta92/clin-rs/wiki), automatically synced from `main`. Edit repository source files to update the wiki.

For installation, quickstart, and general project info, see the [README.md](Overview).

---

## Core Architecture

- [ARCHITECTURE.md](Architecture) — System architecture: view state machine, event loop, rendering pipeline, data flow, threading model, module map
- [DEPENDENCY_PATCHES.md](Dependency-Patches) — Published compatibility parser, maintained YAML backend, safety evidence, and update policy
- [DEVELOPMENT.md](Development) — Repository roles, workspace, CI and coordinated changes
- [RELEASE_CHECKLIST.md](Release-Checklist) — Release blockers, automated proof and interactive acceptance

## Views

- [BASES.md](Bases) — Native Bases: four layouts, public queries, guarded editing, live embeds, safety and acceptance
- [BASES_ACCEPTANCE.md](Bases-Acceptance) — Native audit, release measurements and manual checks
- [LIST_VIEW.md](List-View) — Notes list view: Grid/Tree layout, note format chooser, preview pane
- [GRAPH_VIEW.md](Graph-View) — Force-directed graph view (graf): node/edge construction, physics simulation, rendering, interaction, viewport, search
- [CALENDAR.md](Calendar) — Month/week/day/agenda, scheduling, note references, iCalendar and CalDAV
- [CANVAS.md](Canvas) — Obsidian-compatible canvas view (pinstar): `.canvas` JSON schema, node types, interaction model, key types
- [DRAW.md](Draw) — Freehand drawing canvas: `.draw` format, tool set, shape types, interaction
- [OUTLINE.md](Outline) — Outline view: nested outline parsing, collapsible subtrees, jump-to-section editor navigation
- [SETUP.md](Setup) — First-run setup wizard: vault selection, layout, feature presets, appearance, and keybinds with live preview
- [HELP.md](Help) — Help view: 3-pane layout, up to 8 feature-filtered tabs, keybind index, tips, popup accordion
- [EDITOR.md](Editor) — Editor view: title/body editing and Markdown preview, find popup, soft-wrap, sidebars, wikilink previews, external editor

## Features

- [THEME_SYSTEM.md](Theme-System) — Theme system: 19 built-in themes, color derivation, per-color overrides, AppThemeColors
- [COMMAND_PALETTE.md](Command-Palette) — Command palette and Action trait: available actions, registration, how to add new actions
- [TEMPLATES.md](Templates) — Note template system: TOML file format, template variables, CLI usage
- [IMAGE_RENDERING.md](Image-Rendering) — Native image rendering: ratatui-image, sixel/kitty/iTerm protocols, [image] config, cache/worker
- [SUBNOTES.md](Subnotes) — Subnotes: attached plaintext notes, grid tab, virtual tree folder, radial graph, manager popup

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
├── DEPENDENCY_PATCHES.md Compatibility forks and dependency safety
├── BASES.md              Native Bases implementation and current limits
├── LIST_VIEW.md          Notes list view
├── GRAPH_VIEW.md         Force-directed graph
├── HELP.md               Help: 3-pane, 8 tabs, keybind index, tips, popup accordion
├── CALENDAR.md          Calendar, iCalendar and CalDAV
├── CANVAS.md             Obsidian-compatible canvas
├── DRAW.md               Freehand drawing
├── OUTLINE.md             Outline
├── EDITOR.md             Editor: title/body editing, preview, find, soft-wrap, sidebars, wikilinks
├── SETUP.md              First-run setup wizard
├── THEME_SYSTEM.md       Theme and color system
├── COMMAND_PALETTE.md    Command palette + Action trait
├── IMAGE_RENDERING.md    Native image rendering, ratatui-image, protocols
├── TEMPLATES.md          Note template system
├── SUBNOTES.md           Subnotes: virtual plaintext notes, grid tab, radial graph
├── CONFIG_REFERENCE.md   All config options
├── KEYBIND_PRESETS.md     Keybind presets and sequence syntax
```

- [Upgrading and plaintext recovery](Upgrading) — retired features, legacy-data safety, stable filenames, and recovery privacy.
