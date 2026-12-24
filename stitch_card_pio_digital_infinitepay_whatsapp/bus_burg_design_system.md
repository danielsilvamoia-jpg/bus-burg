---
name: "Bus Burg — Street Food Design System"
description: "Mobile-first street-burger ordering system with Cobalt Street primary, Warm Sand surfaces, and chunky 2px-bordered tactile cards."
---

## Overview

Bus Burg is a mobile-first smash-burger ordering experience built for fast, one-handed browsing and instant checkout. The aesthetic combines **Deep Black** (`#111111`), **Vibrant Crimson Red** (`#C81E1E`), and **Crisp White** (`#FFFFFF` / `#F9F9F9`) with clean modern cards, subtle `1px` borders, `16px` card radii, and zero backdrop blur. The interface feels premium, appetizing, and unmistakable—like a modern artisanal burger house.

## Colors

The light-first palette pairs crisp white cards (`#FFFFFF`) on an off-white canvas (`#F9F9F9`) with a bold black header (`#111111`), high-contrast crimson red (`#C81E1E`) for primary CTAs and prices, and deep forest green reserved strictly for InfinitePay approval and WhatsApp order dispatch.

- **Primary:** Crimson Red (`#C81E1E`) drives primary CTAs, active category pills, and sticky cart totals.
- **Secondary:** Deep Charcoal Black (`#18181B`) anchors headers, secondary badges, and high-contrast typographic hierarchy.
- **Surfaces:** Crisp White (`#FFFFFF`) cards on `#F9F9F9` canvas with subtle `#E4E4E7` hairline dividers.

```yaml
colors:
  success: "#15803D"
  on-success: "#FFFFFF"
  success-container: "#DCFCE7"
  on-success-container: "#14532D"
  light:
    primary: "#C81E1E"
    on-primary: "#FFFFFF"
    primary-container: "#991B1B"
    on-primary-container: "#FFFFFF"
    secondary: "#18181B"
    on-secondary: "#FFFFFF"
    secondary-container: "#F4F4F5"
    on-secondary-container: "#18181B"
    tertiary: "#B91C1C"
    on-tertiary: "#FFFFFF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F9F9F9"
    on-background: "#111111"
    surface: "#F9F9F9"
    surface-dim: "#E4E4E7"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F4F4F5"
    surface-container: "#EEEEEE"
    surface-container-high: "#E4E4E7"
    surface-container-highest: "#D4D4D8"
    on-surface: "#111111"
    surface-variant: "#FEE2E2"
    on-surface-variant: "#52525B"
    outline: "#71717A"
    outline-variant: "#E4E4E7"
    inverse-surface: "#111111"
    inverse-on-surface: "#FFFFFF"
  dark:
    primary: "#FFB4AB"
    on-primary: "#690005"
    primary-container: "#C81E1E"
    on-primary-container: "#FFFFFF"
    secondary: "#E4E4E7"
    on-secondary: "#18181B"
    secondary-container: "#27272A"
    on-secondary-container: "#F4F4F5"
    tertiary: "#FCA5A5"
    on-tertiary: "#7F1D1D"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#121212"
    on-background: "#F4F4F5"
    surface: "#121212"
    surface-dim: "#121212"
    surface-bright: "#27272A"
    surface-container-lowest: "#09090B"
    surface-container-low: "#18181B"
    surface-container: "#1F1F23"
    surface-container-high: "#27272A"
    surface-container-highest: "#3F3F46"
    on-surface: "#F4F4F5"
    surface-variant: "#3F1D1D"
    on-surface-variant: "#A1A1AA"
    outline: "#71717A"
    outline-variant: "#27272A"
    inverse-surface: "#FFFFFF"
    inverse-on-surface: "#111111"
```

## Typography

A high-contrast diner pairing: **Barlow Condensed** delivers punchy, compact headlines and burger titles; **Lexend** ensures effortless mobile legibility for ingredients and checkout forms; **Red Hat Mono** anchors every `R$` price, item count, and order ID with tabular precision.

```yaml
typography:
  display-lg:
    fontFamily: "Barlow Condensed"
    fontSize: 40px
    fontWeight: 800
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Barlow Condensed"
    fontSize: 30px
    fontWeight: 800
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Barlow Condensed"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Barlow Condensed"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Barlow Condensed"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Barlow Condensed"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Lexend"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Lexend"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Lexend"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Lexend"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Lexend"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Lexend"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Lexend"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "Red Hat Mono"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Red Hat Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Mobile-first single-column fluid grid (`390px` base viewport, centered up to `448px` on wider screens) with `16px` page margins and `12px` card gaps for compact high-scan density. Sticky bottom checkout bars reserve `96px` of bottom padding on the scrolling container so the last menu card is never obscured.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 28px
  page-margin: 16px
```

## Elevation & Depth

Clean modern editorial elevation: cards sit on crisp white (`surface-container-lowest`, `#FFFFFF`) framed by subtle `1px` borders (`outline-variant`, `#E4E4E7`) and light ambient shadows, paired with bold black (`inverse-surface`, `#111111`) headers and high-contrast red (`primary`, `#C81E1E`) action bars. Never apply `backdrop-blur` to sticky headers or bottom bars.

## Shapes

Generous `20px` rounded corners on menu and summary cards, `12px` on primary action buttons and quantity steppers, and `9999px` pill radii on category filter chips and status badges.

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 12px
  lg: 20px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Snappy, mechanical feedback: quantity steppers and category chips respond within `100ms` using `transform` and `background-color` only. Bottom checkout bars slide or reveal smoothly in `200ms`. Honour `prefers-reduced-motion` and never animate layout geometry.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Direto, urbano e apetitoso em português brasileiro (`pt-BR`). Evite jargões corporativos; fale como quem atende no balcão do Bus Burg.
- **Capitalisation:** Sentence case para descrições e labels; Title Case curto para nomes de lanches ("Linha 01 Smash", "Expresso Bacon").
- **Button and action labels:** Verbos claros com resultado ("Ir para pagamento • R$ 54,00", "Pagar com InfinitePay", "Enviar pedido no WhatsApp").
- **Numbers & currency:** Sempre `R$ 00,00` com vírgula decimal e `tabular-nums` em `Red Hat Mono`.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Stepper** → `@components/stepper.html` — `stepper-standard`, `stepper-invalid`
