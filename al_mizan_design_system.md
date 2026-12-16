---
name: "Al-Mizan Design System"
description: "Arabic RTL mobile-first financial & accounting design system for الميزان (Al-Mizan), featuring deep navy blue gradients, crisp cool-white surfaces, pure white elevated cards, and warm gold accents."
---

## Overview

**الميزان (Al-Mizan)** is a comprehensive Arabic (`dir="rtl" lang="ar"`) mobile-first financial management and double-entry accounting web application / PWA. Its visual identity balances executive banking authority with modern mobile clarity: deep navy blue (`#0B1F3A` to `#163A6B`) anchors the curved header, hero cards, and primary actions, while a crisp cool-white canvas (`#F4F7FB`) and pure white cards (`#FFFFFF`) keep dense numbers, invoices, and financial statements calm and scannable.

- **Style:** Executive Navy & White Arabic Fintech (light mode, tonal elevation, soft ambient shadows, generous 16px–24px card radii).
- **Directionality:** Strict Right-to-Left (`dir="rtl"` `lang="ar"`) across all layouts, tables, navigation bars, and form controls. Numeric figures, currency amounts, dates, and account codes use `tabular-nums` (`dir="ltr"` inline where needed for codes/SKU/IDs).
- **Brand Mark:** A geometric balance-scale emblem without embedded text inside the icon, paired beside the app title "الميزان".

## Colors

The color system pairs an authoritative Navy Blue & White palette (`#0B1F3A`, `#163A6B`, `#2563EB`, `#F4F7FB`, `#FFFFFF`) with warm gold (`#D97706`) for key financial highlights and accessible foreground tokens that meet WCAG AA (4.5:1+ for text, 3:1+ for UI shapes).

- **Primary (`#0B1F3A`):** Deep Navy Blue used for primary actions, active navigation states, and the curved header gradient start.
- **Secondary (`#163A6B`):** Royal Navy used for secondary accents, gradient endpoints, and supporting financial indicators.
- **Navy Cobalt (`#2563EB`):** Crisp cobalt blue for interactive focus rings, links, and active highlights.
- **Gold Accent (`#D97706`):** Warm gold for key financial highlights, pending/credit badges, and executive callouts.
- **Surface (`#F4F7FB`) & Cards (`#FFFFFF`):** Crisp cool-white page background with pure white elevated cards.

```yaml
colors:
  navy-deep: "#0B1F3A"
  navy-royal: "#163A6B"
  navy-cobalt: "#2563EB"
  ice-bg: "#F4F7FB"
  gold-accent: "#D97706"
  gold-container: "#FEF3C7"
  on-gold-container: "#78350F"
  primary: "#0B1F3A"
  on-primary: "#FFFFFF"
  primary-container: "#DBEAFE"
  on-primary-container: "#0B1F3A"
  secondary: "#163A6B"
  on-secondary: "#FFFFFF"
  secondary-container: "#E0E7FF"
  on-secondary-container: "#1E3A8A"
  tertiary: "#904D00"
  on-tertiary: "#FFFFFF"
  tertiary-container: "#FEF3C7"
  on-tertiary-container: "#78350F"
  success: "#065F46"
  on-success: "#FFFFFF"
  success-container: "#D1FAE5"
  on-success-container: "#064E3B"
  warning: "#904D00"
  on-warning: "#FFFFFF"
  warning-container: "#FEF3C7"
  on-warning-container: "#78350F"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  error-container: "#FEE2E2"
  on-error-container: "#991B1B"
  background: "#F4F7FB"
  on-background: "#0F172A"
  surface: "#F4F7FB"
  on-surface: "#0F172A"
  surface-container-lowest: "#FFFFFF"
  surface-container-low: "#EEF2F7"
  surface-container: "#E2E8F0"
  surface-container-high: "#CBD5E1"
  on-surface-variant: "#475569"
  outline: "#64748B"
  outline-variant: "#CBD5E1"
```

## Typography

**Cairo** is used for headlines, page titles, card titles, and KPI figures for its crisp geometric Arabic proportions and strong weight contrast. **Tajawal** is used for body copy, form labels, table cells, and navigation labels for effortless legibility on mobile screens. **IBM Plex Mono** is used for tabular accounting codes, SKUs, and reference numbers.

```yaml
typography:
  display-lg:
    fontFamily: "Cairo"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: 0px
  display-lg-mobile:
    fontFamily: "Cairo"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: 0px
  headline-lg:
    fontFamily: "Cairo"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Cairo"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Cairo"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Cairo"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Tajawal"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Tajawal"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Cairo"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Tajawal"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Tajawal"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0px
  mono-md:
    fontFamily: "IBM Plex Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

Mobile-first fluid layout (`max-w-md` on phone, expanding cleanly up to `max-w-5xl` on tablet/desktop) with a fixed bottom navigation bar on mobile (`h-16` + safe-area clearance `pb-24` on `<main>`). A 4px/8px spacing rhythm keeps cards, grids, and form rows aligned.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 24px
  page-margin: 16px
```

## Elevation & Depth

Cards sit on `#f2fbf7` using `#ffffff` surfaces with soft emerald-tinted ambient shadows (`shadow-sm` / `shadow-md`) and subtle `outline-variant` borders only on inputs or nested dividers. Avoid heavy dark drop shadows or stacked borders.

## Shapes

Generous rounded corners soften financial density: `16px` (`rounded-lg`) for standard cards and inputs, `24px` (`rounded-xl`) for hero summary cards, modals, and the curved bottom edge of the top app header (`rounded-b-xl` / `24px–28px`), and `9999px` (`rounded-full`) for pills and badges.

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

Snappy, purposeful transitions (`150ms` `ease-out`) for button taps, tab switches, and modal reveals. Never animate layout properties.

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

Clear, trustworthy, modern Arabic financial copy. Action buttons use direct verbs ("إصدار فاتورة", "حفظ المصروف", "تسجيل دفعة", "طباعة / تصدير PDF"). Error and empty states always explain what happened and offer a clear next action—never a blank screen.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
