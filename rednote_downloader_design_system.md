---
name: "RedNote Downloader"
description: "Crisp white SaaS design system with vibrant coral-red accents for fast, trustworthy RedNote video extraction and downloading."
---

## Overview

RedNote Downloader is a modern, high-trust media utility SaaS application. The interface pairs a pure white canvas and generous whitespace with vibrant RedNote coral-red accents, crisp hairline borders, and tactile micro-interactions. Every element is designed to make pasting a link, inspecting video metadata, choosing quality, and downloading feel effortless, fast, and transparent.

Style: **Minimalist Modern SaaS** — clean white surfaces, subtle tinted containers for interactive states, high-contrast typography, and clear semantic status feedback.

## Colors

The palette is anchored by a pure white surface (`#FFFFFF`) for maximum clarity and focus, paired with a high-contrast coral-red primary (`#BB0028`) and vibrant RedNote brand accent (`#FF2442`) for primary actions, active states, and progress indicators. Semantic teal (`#006860`) communicates success states, while deep crimson (`#BA1A1A`) handles validation and extraction errors.

```yaml
colors:
  accent: "#FF2442"
  success: "#006860"
  on-success: "#FFFFFF"
  success-container: "#B2FFF5"
  on-success-container: "#00201D"
  light:
    primary: "#BB0028"
    on-primary: "#FFFFFF"
    primary-container: "#FFEDEB"
    on-primary-container: "#680012"
    secondary: "#AF2D36"
    on-secondary: "#FFFFFF"
    secondary-container: "#FFE1E0"
    on-secondary-container: "#690012"
    tertiary: "#006860"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#B2FFF5"
    on-tertiary-container: "#00201D"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FFFFFF"
    on-background: "#1C1414"
    surface: "#FFFFFF"
    surface-dim: "#F5EDED"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FFF8F7"
    surface-container: "#FFF0EF"
    surface-container-high: "#FFE9E8"
    surface-container-highest: "#FDDAD9"
    on-surface: "#1C1414"
    surface-variant: "#F9ECEB"
    on-surface-variant: "#5E3F3E"
    outline: "#926E6D"
    outline-variant: "#E8D5D4"
    inverse-surface: "#291716"
    inverse-on-surface: "#FFEDEB"
    inverse-primary: "#FFB3B1"
    shadow: "#000000"
    scrim: "#000000"
  dark:
    primary: "#FFB3B1"
    on-primary: "#680012"
    primary-container: "#92001D"
    on-primary-container: "#FFDAD8"
    secondary: "#FFB3B1"
    on-secondary: "#680012"
    secondary-container: "#8E1121"
    on-secondary-container: "#FFDAD8"
    tertiary: "#69D8CD"
    on-tertiary: "#003733"
    tertiary-container: "#00504A"
    on-tertiary-container: "#B2FFF5"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#1A0D0D"
    on-background: "#FDDAD9"
    surface: "#1A0D0D"
    surface-dim: "#140909"
    surface-bright: "#392524"
    surface-container-lowest: "#140909"
    surface-container-low: "#241313"
    surface-container: "#2E1A1A"
    surface-container-high: "#392524"
    surface-container-highest: "#452F2F"
    on-surface: "#FDDAD9"
    surface-variant: "#452F2F"
    on-surface-variant: "#E8BCBB"
    outline: "#AE8786"
    outline-variant: "#5E3F3E"
    inverse-surface: "#FDDAD9"
    inverse-on-surface: "#291716"
    inverse-primary: "#BB0028"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

**Mulish** provides crisp geometric clarity for headlines and hero statements, paired with **Radio Canada Big** for highly legible UI controls, descriptions, and legal copy. **Source Code Pro** is reserved for URL inputs, API endpoint badges, and technical metadata.

```yaml
typography:
  display-lg:
    fontFamily: "Mulish"
    fontSize: 48px
    fontWeight: 800
    lineHeight: 56px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Mulish"
    fontSize: 32px
    fontWeight: 800
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Mulish"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.4px
  headline-lg-mobile:
    fontFamily: "Mulish"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Mulish"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.2px
  title-lg:
    fontFamily: "Mulish"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Radio Canada Big"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Radio Canada Big"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Radio Canada Big"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Radio Canada Big"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Radio Canada Big"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

The layout uses a centered **Fixed-Max-Width Grid** (`max-w-6xl` / `1152px`) on desktop with `24px` page margins, collapsing cleanly to a single-column **Fluid Grid** with `16px` margins on mobile (`390px`). A strict `4px` / `8px` spacing scale ensures vertical rhythm across the hero extractor, preview card, feature grid, FAQ accordion, and legal pages.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 24px
```

## Elevation & Depth

Surfaces rely primarily on **low-contrast hairline outlines** (`outline-variant`) and subtle tonal fills (`surface-container-low`) rather than heavy drop shadows. Only the primary URL extractor card and active video preview card use a soft, diffused ambient shadow to anchor the focal point on the white canvas.

## Shapes

Modern SaaS geometry: `12px` (`md`) for primary inputs and buttons, `16px` (`lg`) for feature and FAQ cards, `24px` (`xl`) for the hero extractor shell, and `full` (`9999px`) for status pills and quality selector chips.

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are crisp and immediate. Button presses, focus rings, and quality chip selections respond in `120ms`. Progress bars and preview card reveals decelerate smoothly over `240ms`. Respect `prefers-reduced-motion` and animate only `transform`, `opacity`, and color.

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
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Clear, helpful, and transparent. Avoid hype or exaggerated claims; explain extraction status and platform limitations plainly.
- **Capitalisation:** Sentence case for headings, buttons, and FAQ items; Title Case for brand and page names.
- **Action labels:** Verb-led outcomes (`Extract Video`, `Download MP4`, `Paste Link`, `Try Another URL`).
- **Errors:** State what went wrong and offer a concrete next step (e.g., `"This video is private or unavailable. Check that the RedNote post is public and try again."`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Accordion** → `@components/accordion.html` — `accordion-single`, `accordion-group`
- **Alert** → `@components/alert.html` — `alert-info`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
