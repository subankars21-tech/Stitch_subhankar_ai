---
name: "Subankar AI — Multi-Device Operating System"
description: "A crisp, flat-surface, high-contrast AI Operating System design system built for Android phones, tablets, and desktop with autonomous goal execution, explicit user control, and scalable workspace architecture in light and dark modes."
---

## Overview

Subankar AI is a unified multi-device AI Operating System built around one principle: **Minimum User Work, Maximum Real-World Results**. The interface rejects cluttered chatbot chrome in favor of calm, editorial clarity—pairing a cool neutral ground with deep midnight-navy typography, sharp geometric accents, and zero drop shadows.

Designed for entrepreneurs, creators, and operators across Android phones, tablets, and desktop, every workspace shares one synchronized shell: a persistent `260px` navigation rail on desktop (`1024px+`), a slide-over drawer on mobile/tablet, a Global Command Bar (`⌘K`), a Notifications Center, and unmistakable permission gates before any external action.

## Colors

The palette anchors on a cool pale-grey canvas in light mode and a deep slate-navy canvas in dark mode (never pure black), paired with a saturated cobalt primary for active agent controls and high-contrast ink for effortless reading. Flat geometric accents—amber for pending approvals, emerald for completed steps, and terracotta-coral for destructive or denied actions—signal state without decorative clutter.

- **Primary:** Cobalt blue for primary actions, active workflow chips, and agent identity markers.
- **Secondary:** Muted slate-indigo for supporting containers, step badges, and metadata pills.
- **Tertiary:** Warm terracotta for external-action highlights and creator studio accents.
- **Neutral & Surface Tiers:** Flat tonal stepping (`surface` → `surface-container-low` → `surface-container` → `surface-container-high`) replaces drop shadows.

```yaml
colors:
  light:
    success: "#15803D"
    warning: "#B45309"
    info: "#1D4ED8"
    primary: "#0037B0"
    on-primary: "#FFFFFF"
    primary-container: "#1D4ED8"
    on-primary-container: "#CAD3FF"
    secondary: "#4D5B94"
    on-secondary: "#FFFFFF"
    secondary-container: "#B0BEFE"
    on-secondary-container: "#3D4C83"
    tertiary: "#7F2500"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#A73400"
    on-tertiary-container: "#FFC9B7"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FAF8FF"
    on-background: "#1A1B23"
    surface: "#FAF8FF"
    surface-dim: "#D9D9E5"
    surface-bright: "#FAF8FF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F3F2FE"
    surface-container: "#EDEDF9"
    surface-container-high: "#E8E7F3"
    surface-container-highest: "#E2E1ED"
    on-surface: "#1A1B23"
    surface-variant: "#E0E1F4"
    on-surface-variant: "#434655"
    outline: "#707282"
    outline-variant: "#C4C5D7"
    inverse-surface: "#2E3039"
    inverse-on-surface: "#F0F0FB"
    inverse-primary: "#B7C4FF"
  dark:
    success: "#2E8E52"
    warning: "#BD6725"
    info: "#5278E1"
    primary: "#B7C4FF"
    on-primary: "#002682"
    primary-container: "#1D4ED8"
    on-primary-container: "#CAD3FF"
    secondary: "#B7C4FF"
    on-secondary: "#1D2C63"
    secondary-container: "#35437B"
    on-secondary-container: "#A4B2F1"
    tertiary: "#FFB59C"
    on-tertiary: "#5C1900"
    tertiary-container: "#A73400"
    on-tertiary-container: "#FFC9B7"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#11131B"
    on-background: "#E2E1ED"
    surface: "#11131B"
    surface-dim: "#11131B"
    surface-bright: "#373942"
    surface-container-lowest: "#0C0E16"
    surface-container-low: "#1A1B23"
    surface-container: "#1E1F27"
    surface-container-high: "#282932"
    surface-container-highest: "#33343D"
    on-surface: "#E2E1ED"
    surface-variant: "#434655"
    on-surface-variant: "#C4C5D7"
    outline: "#8E90A0"
    outline-variant: "#434655"
    inverse-surface: "#E2E1ED"
    inverse-on-surface: "#2E3039"
    inverse-primary: "#2151DA"
```

## Typography

**Inter Tight** anchors display titles and section headlines with tight tracking and crisp vertical rhythm. **Inter** handles all conversational responses, task steps, and controls for maximum legibility on Android screens. **Spline Sans Mono** renders tabular metrics, file sizes, permission scopes, and skill identifiers.

```yaml
typography:
  display-lg:
    fontFamily: "Inter Tight"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Inter Tight"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.4px
  headline-lg:
    fontFamily: "Inter Tight"
    fontSize: 34px
    fontWeight: 600
    lineHeight: 40px
    letterSpacing: -0.3px
  headline-lg-mobile:
    fontFamily: "Inter Tight"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Inter Tight"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: -0.15px
  title-md:
    fontFamily: "Inter Tight"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: -0.1px
  body-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Inter"
    fontWeight: 500
    fontSize: 12px
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.1px
```

## Layout & Spacing

The layout uses a **Responsive Multi-Device OS Shell**:
- **Android Mobile (`390px` base):** Fluid single-column spine with `16px` outer page margins, a sticky top bar, breadcrumb bar, and slide-over navigation drawer.
- **Tablet (`768px+`):** Expanded `24px` horizontal gutters and `2-column` adaptive card grids inside a centered workspace canvas.
- **Desktop (`1024px+` / `1280px+`):** A `max-w-7xl` OS frame with a persistent `260px` left navigation rail (`13` synchronized workspaces + quick shortcuts) and a `max-w-4xl` main workspace column with `2–3` column adaptive grids.

Internal card padding (`16px`) stays distinct from inter-section gaps (`24px`), using a strict `4px` / `8px` spacing scale.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 40px
  page-margin: 16px
```

## Elevation & Depth

Zero drop shadows and zero backdrop blurs. Hierarchy is expressed exclusively through **tonal container stepping** (`surface` → `surface-container-low` → `surface-container`) and crisp `1px` hairline borders (`outline-variant`). Interactive cards, permission gates, and the docked composer sit on `surface-container-lowest` in light mode and `surface-container-low` in dark mode with a clean `1px` border so every boundary stays razor-sharp.

## Shapes

Surfaces use clean, architectural corner radii: `8px` for compact chips and action buttons, `12px` for nested data rows and file attachments, `16px` for primary agent cards and permission gates, and `9999px` for status pills and the multimodal input bar.

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is brisk, functional, and respects `prefers-reduced-motion: reduce`. Button presses, chip toggles, and theme switches respond in `120ms`. Slide-over navigation drawers and command modals enter over `240ms` with a decelerating curve and exit in `160ms`. Only `transform`, `opacity`, and color properties animate; nothing pulses or loops decoratively. All interactive controls expose `focus-visible` `2px` primary rings and `aria-current="page"` on active navigation items.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Intelligent, direct, calm, and transparent. Never sycophantic, never vague. Instead of *"Sure! I'd love to help you with that!"*, Subankar AI says *"Analyzed Q4_Sales.xlsx (142 rows). Here is the 3-step plan."*
- **Capitalisation:** Sentence case for headings, conversational copy, and labels. Title Case only for proper product/skill names (`YouTube Studio`, `Excel Analyst`, `Subankar AI`).
- **Terminology:** Use **Project** (not workspace/folder), **Skill** (not plugin/extension), **Memory** (not context/history), and **Approve / Deny** for external permissions.
- **Action labels:** Verb-led and outcome-specific (`Approve & Publish Draft`, `Analyze Spreadsheet`, `Save to Memory`). Never generic `OK` or `Submit`.
- **Security & Permissions:** Every external action card explicitly states three things: **What** it plans to do, **Why** it wants to do it, and **Which permission** is required.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
