---
name: "Team Hub — Glassmorphism SaaS"
description: "Futuristic dark-mode glassmorphism design system for Team Hub, an all-in-one team collaboration SaaS platform."
---

## Overview

Team Hub is a premium, futuristic glassmorphism SaaS collaboration platform designed for student teams, hackathon builders, startups, and modern organizations. The visual language pairs deep obsidian-navy surfaces with translucent frosted glass panels, razor-thin luminous borders, and disciplined violet, blue, and cyan accents.

The interface avoids noisy neon blobs, heavy gradients, or cluttered chrome. Hierarchy is driven by layered surface depth, crisp Inter typography, generous breathing room, and restrained status indicators.

## Colors

The palette anchors on a deep obsidian canvas (`#080B16`) and midnight navy secondary surface (`#101629`), letting translucent glass cards and high-contrast slate typography (`#F8FAFC` / `#94A3B8`) read effortlessly.

- **Primary Violet (`#8B5CF6`)**: Primary brand actions, active navigation states, and key focus rings.
- **Secondary Blue (`#3B82F6`)**: Supporting interactive controls, secondary charts, and collaborative badges.
- **Accent Cyan (`#22D3EE`)**: Live status indicators, progress highlights, and subtle data accents.
- **Semantic Status**: Success (`#22C55E`), Warning (`#F59E0B`), and Danger (`#EF4444`) are reserved strictly for state feedback, priority badges, and destructive actions.

```yaml
colors:
  primary: "#8B5CF6"
  on-primary: "#080B16"
  primary-container: "#3C0091"
  on-primary-container: "#E9DDFF"
  secondary: "#3B82F6"
  on-secondary: "#080B16"
  secondary-container: "#002E6A"
  on-secondary-container: "#D8E2FF"
  tertiary: "#22D3EE"
  on-tertiary: "#080B16"
  tertiary-container: "#00363E"
  on-tertiary-container: "#A2EEFF"
  surface: "#080B16"
  on-surface: "#F8FAFC"
  surface-container-low: "#101629"
  surface-container: "#161E36"
  surface-container-high: "#1E2946"
  on-surface-variant: "#94A3B8"
  outline: "#334155"
  outline-variant: "#1E2946"
  success: "#22C55E"
  on-success: "#052E16"
  warning: "#F59E0B"
  on-warning: "#451A03"
  danger: "#EF4444"
  on-danger: "#1E1C1C"
```

## Typography

Team Hub uses **Inter** across all headlines, navigation, and body copy for crisp geometric legibility at every density, paired with **JetBrains Mono** for team IDs, 6-digit invite codes, timestamps, and tabular metrics.

```yaml
typography:
  display-lg:
    fontFamily: "Inter"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 52px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Inter"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.5px
  headline-md:
    fontFamily: "Inter"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.15px
  title-md:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.25px
  label-sm:
    fontFamily: "Inter"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.4px
  mono-md:
    fontFamily: "JetBrains Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop screens (`1280px+`) use a collapsible `248px` left navigation rail paired with a fluid main workspace (`12-column` CSS Grid with `24px` gutters) and optional contextual right panels (`320px`). On mobile (`< 768px`), the sidebar collapses into a slide-out drawer with a compact top header and fixed bottom navigation dock.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 40px
  page-margin: 24px
```

## Elevation & Depth

Depth is achieved through **translucent glassmorphism** rather than heavy drop shadows:
- **Base Canvas (`surface`)**: Deep `#080B16` obsidian background.
- **Glass Panels**: `bg-surface-container/60` with `backdrop-blur-md` and a crisp `1px` `border-outline/50` hairline border.
- **Elevated Modals & Popovers**: `bg-surface-container-high/85` with `backdrop-blur-xl` and soft ambient shadow.
- **Controlled Glow**: Subtle violet ring (`ring-1 ring-primary/30`) reserved for active focus, selected team cards, and primary CTAs.

## Shapes

All interactive controls and glass containers use smooth, consistent corner radii on a 4px grid.

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp, responsive, and restrained (`transform`, `opacity`, and `color` only). No looping ambient animations or decorative pulsing dots.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone**: Clear, confident, and collaborative. Avoid hype or buzzwords ("seamlessly", "reimagine", "elevate").
- **Capitalisation**: Sentence case for headings, labels, and navigation items; title case for brand (`TEAM HUB`) and proper team/project names.
- **Action Labels**: Specific verb-first phrases (`Create Team`, `Join with Code`, `Invite Member`, `Add Task`).
- **Numbers & Codes**: Use `tabular-nums` for task counts, completion percentages, deadlines, and `JetBrains Mono` for 6-digit invite codes and Team IDs.
- **Auth & Privacy**: Never imply OAuth/social sign-in or server-backed encryption for local browser storage; label local prototype persistence clearly where relevant.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Avatar** → `@components/avatar.html` — `avatar-image`, `avatar-editable`
- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
