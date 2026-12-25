---
name: "VendeLive — Design System"
description: "Clean, friendly light-first design system for VendeLive, a mobile live shopping platform built on pure white surfaces, soft gray cards, and electric blue accents."
---

## Overview

VendeLive is a mobile-first live shopping app that makes real-time product discovery and instant purchasing feel effortless, trustworthy, and energetic. The visual language pairs a pure white canvas with soft cool-gray containers and vibrant electric blue actions so live video moments, flash offers, and sign-in controls stay clear without visual clutter.

The style is **Modern Minimalist** with **Approachable** warmth: generous whitespace, pill-shaped primary actions, and crisp typographic hierarchy keep the interface calm and inviting for everyday shoppers.

## Colors

The palette centers on a pure white background (`#FFFFFF`) and soft gray card surfaces (`#F5F6F8`) so product photography and live-stream previews stand out naturally. Electric blue (`#2563EB`) anchors primary actions and interactive focus, paired with deep slate neutrals for high-legibility typography.

- **Primary (`#2563EB`):** Electric blue for primary buttons, active states, and key brand highlights.
- **Surfaces (`#FFFFFF` / `#F5F6F8`):** Pure white page background with soft gray cards and input containers for gentle, borderless separation.
- **Neutrals (`#191B23` / `#5C5E68`):** High-contrast ink for headlines and labels, with muted slate for secondary metadata and legal copy.
- **Semantic (`#DC2626` / `#16A34A`):** Reserved strictly for live-stream indicators, error states, and order confirmations.

```yaml
colors:
  live-red: "#DC2626"
  on-live-red: "#FFFFFF"
  success: "#16A34A"
  on-success: "#272727"
  light:
    primary: "#2563EB"
    on-primary: "#FFFFFF"
    primary-container: "#DBE1FF"
    on-primary-container: "#00174B"
    secondary: "#495C95"
    on-secondary: "#FFFFFF"
    secondary-container: "#EEF0FF"
    on-secondary-container: "#182D63"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FFFFFF"
    on-background: "#191B23"
    surface: "#FFFFFF"
    surface-dim: "#E8EAEE"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F5F6F8"
    surface-container: "#F5F6F8"
    surface-container-high: "#ECEEF2"
    surface-container-highest: "#E1E4EA"
    on-surface: "#191B23"
    surface-variant: "#E5E7EB"
    on-surface-variant: "#5C5E68"
    outline: "#737686"
    outline-variant: "#D5D8E0"
  dark:
    primary: "#B4C5FF"
    on-primary: "#002A78"
    primary-container: "#2563EB"
    on-primary-container: "#EEEFFF"
    secondary: "#B4C5FF"
    on-secondary: "#182D63"
    secondary-container: "#33467E"
    on-secondary-container: "#DBE1FF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#11131B"
    on-background: "#E1E2ED"
    surface: "#11131B"
    surface-dim: "#11131B"
    surface-bright: "#373942"
    surface-container-lowest: "#0C0E16"
    surface-container-low: "#191B23"
    surface-container: "#1D1F27"
    surface-container-high: "#282A32"
    surface-container-highest: "#32343D"
    on-surface: "#E1E2ED"
    surface-variant: "#434655"
    on-surface-variant: "#C3C6D7"
    outline: "#8D90A0"
    outline-variant: "#434655"
```

## Typography

VendeLive pairs **Rubik** for friendly, approachable headlines and brand moments with **Plus Jakarta Sans** for clean, legible UI copy, form inputs, and action labels. **Red Hat Mono** is reserved for live viewer counts, countdown timers, and tabular offer prices.

```yaml
typography:
  display-lg:
    fontFamily: "Rubik"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Rubik"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.4px
  headline-lg:
    fontFamily: "Rubik"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Rubik"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.2px
  mono-sm:
    fontFamily: "Red Hat Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

The layout uses a **Fluid Grid** tailored for mobile viewports (`390px` base width) with `20px` horizontal page margins and a strict `4px` / `8px` spacing scale. Sections stack vertically with generous breathing room, keeping the primary visual showcase at the top and thumb-friendly authentication actions anchored comfortably below.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 32px
  page-margin: 20px
```

## Elevation & Depth

Hierarchy relies on **tonal surface layering** rather than heavy drop shadows. Pure white (`#FFFFFF`) forms the base canvas, while soft gray (`#F5F6F8`) defines cards, visual showcase frames, and form inputs. Subtle hairline borders (`outline-variant`) are used only on social sign-in buttons and active input focus states. Floating offer bubbles over visual media may use a soft, diffused ambient shadow (`0 6px 20px rgba(25, 27, 35, 0.08)`) to remain legible without feeling heavy.

## Shapes

Friendly, tactile geometry defines VendeLive. Primary action buttons, social sign-in buttons, and offer bubbles use full pill radii (`9999px`) for an inviting mobile feel. Showcase cards and containers use generous `24px` corners, while text inputs use `16px` rounded corners.

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp, responsive, and understated. Button presses and input focus transitions land quickly (`120ms`) so every tap feels immediate. Floating offer bubbles use gentle entrance deceleration (`250ms`), with no distracting continuous animations.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

VendeLive speaks in **warm, direct, everyday Spanish**—friendly and energetic without hype or jargon.

- **Tone of voice:** Approachable, clear, and trustworthy.
- **Capitalisation:** Sentence case across all headings, buttons, and labels (e.g., `"Continuar con Google"`, `"Teléfono o correo electrónico"`).
- **Action labels:** Clear, concise verbs or standard sign-in phrases (`"Entrar"`, `"Continuar con Google"`, `"Continuar con Apple"`).
- **Legal & helper copy:** Discreet, concise, and low-contrast without obscuring readability.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
