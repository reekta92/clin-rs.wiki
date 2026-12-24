> Synced from [docs/INDEX.md](https://github.com/reekta92/clin-rs/blob/59eb00253b81c99e8010fb52ba3aa368bfe125e6/docs/INDEX.md). Edit the source file, not this wiki page.

# clin-rs Documentation

Welcome to clin-rs technical documentation. This index lists all documentation files with brief descriptions.

These documents are also available in the [GitHub Wiki](https://github.com/reekta92/clin-rs/wiki), automatically synced from `main`. Edit repository source files to update the wiki.

For a quick start and project overview, see the [README.md](Overview).
See [Installation](Installation) for platform instructions and [CLI commands](Cli) for shell workflows.

---

## Core Architecture

- [ARCHITECTURE.md](Architecture) — System architecture: view state machine, event loop, rendering pipeline, data flow, threading model, module map
- [DEPENDENCY_PATCHES.md](Dependency-Patches) — Published compatibility parser, maintained YAML backend, safety evidence, and update policy
- [DEVELOPMENT.md](Development) — Repository roles, workspace, CI and coordinated changes
- [RELEASE_CHECKLIST.md](Release-Checklist) — Release blockers, automated proof and interactive acceptance
- [PERFORMANCE.md](Performance) — Worker/cache ownership, resource limits and reproducible benchmarks

## Views

- [BASES.md](Bases) — Native Bases: four layouts, public queries, guarded editing, live embeds, safety and acceptance checks
- [BASES_ACCEPTANCE.md](Bases-Acceptance) — Reproducible native workflow and compatibility checks
- [LIST_VIEW.md](List-View) — Notes list view: Grid/Tree/List/Multi layouts, note format chooser, preview pane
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

- [README.md](Overview) — Overview, installation choices, and quick start
- [INSTALLATION.md](Installation) — Platform instructions, terminal setup, and optional tools
- [CLI.md](Cli) — Commands, shell input, templates, and configuration paths
- [CONFIG_REFERENCE.md](Configuration-Reference) — Full configuration reference: all config options, preset keybind files, graf config sections
- [KEYBIND_PRESETS.md](Keybind-Presets) — Keybind presets: Helix, Vim, and Emacs presets and sequence syntax
---

- [UPGRADING.md](Upgrading) — Retired features, legacy-data safety, stable filenames, and recovery privacy.
