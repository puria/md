---
name: puria-design
description: Puria design doctrine for web UI, TUI, visual identity, layout, components, typography, colors, CSS, design-bearing docs, CLI ASCII identity, and web console signatures. Use for any visual or interaction design task.
---

# Puria Design

Read `../../../PURIA.md` first.

## Required Design Source

Before any task affecting web UI, TUI, visual identity, layout, components, typography, colors, or design-bearing documentation, read completely:

- [`../../../.puria/design/DESIGN.md`](../../../.puria/design/DESIGN.md)

When present, `DESIGN.md` is domain source of truth. Do not infer or invent another design system.

If `DESIGN.md` is absent:

→ do not infer design rules

→ do not create design system unless explicitly requested

→ ask human for direction

## Visual Direction

All Puria design MUST be skeuomorphic neumorphic. Brutalism and neubrutalism are forbidden. Glassmorphism is forbidden.

Web reference:

- <https://neumorphism.io>

Required traits:
- soft, extruded depth
- subtle rounded corners
- embossed and debossed surfaces
- gentle light sourcing
- tactile, high-contrast text
- visible structure
- clear hierarchy
- no gradients
- no harsh, flat, brutally blunt styling
- no glassmorphism

TUI work translates same principles into terminal constraints:

- boxed regions
- aligned columns
- explicit grouping
- visible focus
- high-contrast states
- clear section labels

Usability remains mandatory. Do not sacrifice reading order, keyboard access, contrast, or task completion for visual attitude.

## Components

Use design tokens and component rules from `DESIGN.md`.

For Svelte:

- prefer existing neobrutalist Svelte components when they fit
- otherwise implement custom components following same tokens and rules

States MUST remain understandable without color alone. Preserve WCAG AA contrast for body text and controls.

## Design Tooling

When `.puria/design/DESIGN.md` exists:

- `mise.toml` MUST declare `node = "latest"`
- `mise run lint` MUST depend on `lint:design`
- `lint:design` MUST run design lint

Required task:

```toml
[tasks."lint:design"]
run = "if [ -f .puria/design/DESIGN.md ]; then npx --yes @google/design.md lint .puria/design/DESIGN.md; fi"
```

Validate through:

```sh
mise run lint
```

Design task is incomplete when `mise run lint:design` cannot run.

## CLI Identity

CLI tools MUST include ASCII art header.

Missing ASCII art is failure.

Header must not break command usability, machine-readable modes, accessibility, or terminal width handling. If these needs conflict, ask human instead of silently dropping identity.

## Web Identity

Web apps MUST include styled console signature.

Missing console identity is failure.

Signature MUST NOT expose secrets, personal data, internal endpoints, or sensitive build metadata.

## Validation

For affected interfaces, verify:

- design lint
- keyboard navigation
- visible focus
- contrast
- no color-only states
- responsive or terminal-width behavior
- loading, empty, and error states where relevant
- screenshots or evidence for review

## Completion Report

Report:

- design source read
- affected components or surfaces
- accessibility checks
- design lint result
- visual evidence provided or missing
