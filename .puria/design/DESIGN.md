---
version: alpha
name: Puria Skeuomorphic Neumorphic
description: Mandatory visual identity for every Puria web UI, TUI, and design-bearing artifact.
colors:
  primary: "#2D2D3A"
  secondary: "#E0E5EC"
  tertiary: "#A3B1C6"
  accent-pink: "#F0A0B5"
  accent-blue: "#A0BFE0"
  accent-green: "#A8D5BA"
  accent-orange: "#F0C0A0"
  accent-lavender: "#C8BFE0"
typography:
  display:
    fontFamily: Nunito
    fontSize: 48px
    fontWeight: 800
    lineHeight: 1
    letterSpacing: 0em
  heading:
    fontFamily: Nunito Sans
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: 0em
  body:
    fontFamily: Nunito Sans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0em
  label:
    fontFamily: Nunito
    fontSize: 12px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.06em
rounded:
  none: 0px
  tight: 8px
  max: 24px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
components:
  surface:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.primary}"
    typography: "{typography.body}"
    rounded: "{rounded.tight}"
    padding: "{spacing.md}"
  button-primary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.primary}"
    typography: "{typography.label}"
    rounded: "{rounded.max}"
    padding: "{spacing.sm}"
  input:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.primary}"
    typography: "{typography.body}"
    rounded: "{rounded.tight}"
    padding: "{spacing.sm}"
  badge:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.primary}"
    typography: "{typography.label}"
    rounded: "{rounded.max}"
    padding: "{spacing.xs}"
  danger:
    backgroundColor: "{colors.accent-pink}"
    textColor: "{colors.primary}"
    typography: "{typography.label}"
    rounded: "{rounded.tight}"
    padding: "{spacing.sm}"
  success:
    backgroundColor: "{colors.accent-green}"
    textColor: "{colors.primary}"
    typography: "{typography.label}"
    rounded: "{rounded.tight}"
    padding: "{spacing.sm}"
  warning:
    backgroundColor: "{colors.accent-orange}"
    textColor: "{colors.primary}"
    typography: "{typography.label}"
    rounded: "{rounded.tight}"
    padding: "{spacing.sm}"
  tertiary-accent:
    backgroundColor: "{colors.accent-lavender}"
    textColor: "{colors.primary}"
    typography: "{typography.label}"
    rounded: "{rounded.tight}"
    padding: "{spacing.sm}"
---

# Puria Skeuomorphic Neumorphic Design

## Overview

All Puria design is skeuomorphic neumorphic. The interface must imitate real-world materials instead of hiding them: soft extruded depth, rounded subtle edges, embossed and debossed surfaces, gentle light sourcing, and a restrained palette with tactile contrast.

The design reference is neumorphism (soft UI). Web UI must follow that reference directly. TUI work must translate the same principles into terminal constraints: boxed regions, visible depth, clear hierarchy, explicit grouping, and minimal ornamental harshness.

Design must remain usable. Neumorphism here means tactile and structured, not low contrast, inaccessible, or randomly soft.

## Colors

The palette uses soft off-white structural surfaces with subtle depth tones and a restrained set of muted accents.

- **Primary (#2D2D3A):** text, icons, and structural marks.
- **Off-White (#E0E5EC):** default page and panel background.
- **Soft Accents (#A3B1C6 and others):** highlights, badges, and state accents.

Do not use gradients, translucent glass effects, blur, low-contrast gray-on-gray UI, or ambient shadows. Glassmorphism is explicitly forbidden.

## Typography

Use soft display type for major moments, a strong rounded sans for headings, readable sans text for body copy, and rounded labels for tokens and technical metadata.

- **Display:** Nunito 800, large, soft, and reserved for hero-scale text or major section identity.
- **Heading:** Nunito Sans 700 for cards, panels, navigation groups, and section headings.
- **Body:** Nunito Sans 400 for readable operational text.
- **Label:** Nunito 700 for small labels, badges, counters, metadata, shortcuts, and CLI/TUI identity.

## Layout

Use explicit grids and obvious grouping. Panels, cards, forms, and tool regions should look assembled from discrete soft blocks.

## Elevation & Depth

Depth is soft, extruded, and tactile. Use subtle dual shadows.

- **Small:** `3px 3px 6px #b8b9be, -3px -3px 6px #ffffff` for badges, chips, inline controls, and minor affordances.
- **Medium:** `6px 6px 12px #b8b9be, -6px -6px 12px #ffffff` for buttons, cards, panels, and primary interactive elements.
- **Large:** `10px 10px 20px #b8b9be, -10px -10px 20px #ffffff` for modals, hero elements, overlays, and high-priority focus.

Do not use hard offset shadows, soft ambient glass, or glassmorphism.

## Shapes

Corners are rounded by default.

- Default radius: `8px`
- Maximum ordinary radius: `24px`
- Avoid pills unless the product domain already requires them.

Borders are subtle and should usually be `1px` solid #d1d9e6. Deviate only for hierarchy or terminal constraints.

## Components

Buttons, inputs, cards, modals, sidebars, tabs, menus, tables, banners, and command surfaces must use soft shadows and clear state changes.

Primary buttons use secondary fill, primary text, and soft shadow. Hover or active states may invert or press the element.

Inputs use secondary fill, primary text, no soft glow, and explicit focus states. Errors must use both color and text or iconography, never color alone.

## Do's and Don'ts

Do:
- Use soft shadows, rounded corners, flat muted fills, and obvious grouping.
- Keep body text readable and operational UI scannable.
- Maintain WCAG AA contrast for body text and interactive controls.
- Use one neutral base and one to three accents per screen.
- Make state, focus, and hierarchy visible.

Don't:
- Use gradients, glassmorphism, blurred glass effects, muted SaaS neutrals, or decorative harshness.
- Let every element compete at maximum saturation.
- Sacrifice reading order or task completion for visual attitude.
- Rely on color alone to communicate meaning.
- Create a non-neumorphic UI for Puria projects.
- Use glassmorphism anywhere.