---
name: "LIBRABOOK — Digital Library System"
description: "A modern, trustworthy, and crisp blue-anchored design system for the LIBRABOOK digital library and book borrowing platform."
---

## Overview

LIBRABOOK is a modern digital library and book borrowing platform built to make discovering, exploring, and borrowing books effortless. Its visual language is **Corporate / Modern**—structured, trustworthy, and welcoming—anchored by deep navy authority (`#102E68`), vibrant royal blue actions (`#1760B5`), and airy ice-blue surfaces (`#F3F7FC`) over crisp white (`#FFFFFF`).

Designed primarily for guest visitors browsing the catalog before registering, the interface prioritizes scannability, generous whitespace, clear typographic hierarchy, and zero visual clutter.

## Colors

The palette is strictly unified around the blue identity of the LIBRABOOK logo, avoiding green, beige, or earthy tones across all surfaces and decorative elements. A single semantic green indicator is reserved exclusively for real-time book availability status.

- **Primary (`#102E68`):** Deep Navy Blue for primary brand anchors, solid CTA buttons, headings, and the full-width membership & footer sections.
- **Secondary (`#1760B5`):** Royal Blue for interactive links, outlined button accents, and primary search actions.
- **Accent (`#4B91E3`):** Light Blue for subtle highlights, icon accents, and hover states.
- **Supporting Surface (`#F3F7FC`):** Very Light Blue for category cards, subtle section alternation, and input backgrounds.

```yaml
colors:
  navy-primary: "#102E68"
  royal-secondary: "#1760B5"
  light-accent: "#4B91E3"
  ice-blue: "#F3F7FC"
  status-available: "#16A34A"
  status-available-bg: "#DCFCE7"
  on-status-available: "#0B2D19"
  status-borrowed: "#D97706"
  status-borrowed-bg: "#FEF3C7"
  on-status-borrowed: "#461F09"
  light:
    primary: "#102E68"
    on-primary: "#FFFFFF"
    primary-container: "#DAE2FF"
    on-primary-container: "#001946"
    secondary: "#1760B5"
    on-secondary: "#FFFFFF"
    secondary-container: "#D6E3FF"
    on-secondary-container: "#003063"
    tertiary: "#4B91E3"
    on-tertiary: "#282828"
    tertiary-container: "#EBF1FF"
    on-tertiary-container: "#00315D"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FFFFFF"
    on-background: "#1A1B20"
    surface: "#FFFFFF"
    surface-dim: "#E3E2E7"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F3F7FC"
    surface-container: "#EBF1FF"
    surface-container-high: "#E1E2ED"
    surface-container-highest: "#D6E3FF"
    on-surface: "#102E68"
    on-surface-muted: "#444650"
    surface-variant: "#F3F7FC"
    on-surface-variant: "#444650"
    outline: "#747781"
    outline-variant: "#D6E3FF"
    inverse-surface: "#102E68"
    inverse-on-surface: "#FFFFFF"
    inverse-primary: "#B1C5FF"
  dark:
    primary: "#B1C5FF"
    on-primary: "#0F2D67"
    primary-container: "#102E68"
    on-primary-container: "#DAE2FF"
    secondary: "#A9C7FF"
    on-secondary: "#003063"
    secondary-container: "#1760B5"
    on-secondary-container: "#D6E3FF"
    tertiary: "#A3C9FF"
    on-tertiary: "#00315D"
    tertiary-container: "#004883"
    on-tertiary-container: "#D3E3FF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#0B162C"
    on-background: "#F3F7FC"
    surface: "#102E68"
    surface-dim: "#0B162C"
    surface-bright: "#1D3E7E"
    surface-container-lowest: "#081122"
    surface-container-low: "#102E68"
    surface-container: "#16387A"
    surface-container-high: "#1E448C"
    surface-container-highest: "#26509E"
    on-surface: "#FFFFFF"
    on-surface-muted: "#D6E3FF"
    surface-variant: "#1E448C"
    on-surface-variant: "#D6E3FF"
    outline: "#778FCF"
    outline-variant: "#2B447F"
    inverse-surface: "#FFFFFF"
    inverse-on-surface: "#102E68"
    inverse-primary: "#102E68"
```

## Typography

**Poppins** provides a confident, geometric display and heading voice, while **Inter** delivers crisp legibility for body copy, metadata, and search inputs. **Source Code Pro** is reserved for ISBN or catalog identifiers when needed. Every display/headline level above `32px` includes a `-mobile` counterpart.

```yaml
typography:
  display-lg:
    fontFamily: "Poppins"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 58px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Poppins"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Poppins"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Poppins"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Poppins"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 36px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Poppins"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Poppins"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

A **Fixed-Max-Width Grid** (`1280px` max container width) anchors desktop layouts with a 12-column structure and `24px` gutters, collapsing cleanly to 2-column tablets (`md:`) and single-column mobile (`sm:`). An `8px` base spacing scale keeps section padding (`64px`–`80px`) distinct from internal card padding (`20px`–`24px`).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 48px
  section-lg: 72px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on **tonal surface contrast** (`#FFFFFF` vs. `#F3F7FC`) paired with **subtle hairline blue-tinted borders** (`outline-variant: #D6E3FF`) and **soft ambient shadows** on interactive cards and search bars. Heavy drop shadows and glassmorphism blurs are avoided to keep the reading environment calm and crisp.

## Shapes

All interactive controls, search bars, and content cards use **generous rounded corners** (`12px`–`16px` for cards, `10px`–`12px` for buttons and inputs, `9999px` for status pills and category badges) to feel approachable and modern.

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

Interactions are crisp and responsive. Button hovers, card elevations, and link transitions complete quickly using `transform`, `opacity`, and color transitions without layout shifts.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Language:** Indonesian (`id`), warm, clear, and encouraging.
- **Tone:** Helpful, scholarly yet accessible—inviting guests to explore without friction.
- **Guest Rules:** Never display member-only features (borrowing history, personal dashboard) on the guest homepage. Actions requiring membership ("Pinjam Buku", "Reservasi", "Daftar sebagai Anggota") guide guests smoothly toward Login or Registration.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Searchbar** → `@components/searchbar.html` — `searchbar-standard`, `searchbar-with-suggestions`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
