---
name: WunderUI
tagline: React and Figma design system for dashboards and AI products, with rules agents can read.
updated_at: 2026-12-20T12:00:00+01:00
published_at: 2026-10-10T14:00:00+02:00
author: WunderUI
author_url: https://wunderui.com
source_url: https://wunderui.com
spec: webdesignhot/0.2
profile: catalog
quality: curated
categories: [design-tools, dev-tools, saas]
tags: [light, dark, minimal, sans, indigo, dashboard, ai, data-dense]
preview_swatch: ['#ffffff', '#555cf3', '#000000']
description: 'WunderUI is a design system for SaaS dashboards and AI products with the same components and tokens in React and Figma. White cards on a near-white canvas, one indigo accent `#555CF3`, hairline borders and tint badges carry the look. This entry describes the Inter-based component system, not the marketing homepage.'

aliases:
  background: bg
  foreground: text
  primary: brand
  primary-foreground: on-brand
  border: border
  ring: ring
  muted: text-faint
  danger: danger

colors:
  bg: '#ffffff'                  # --background, --card, --popover
  canvas: '#f9fbfc'              # --bg-page, --sidebar
  surface: '#ffffff'             # --card
  muted: '#f1f5f7'               # --muted, --subtle, --accent
  border: '#f1f5f7'              # --border: card ring and dividers
  border-control: '#d9e1e7'      # --border-control: plain buttons
  input: '#d9e1e7'               # --input: form-field border
  text: '#000000'                # --foreground
  text-dim: '#454648'            # --text-secondary
  text-faint: '#6e6e70'          # --text-tertiary
  placeholder: '#5a7383'         # --muted-foreground
  brand: '#555cf3'               # --primary
  brand-hover: '#444ac2'         # --brand-700
  brand-pressed: '#333792'       # --brand-800
  on-brand: '#ffffff'            # --primary-foreground
  ring: '#555cf3'                # --ring
  focus-halo: '#bbbefa'          # --indigo-300
  link: '#555cf3'                # --text-link
  success: '#1ad598'             # --success (fill, not text)
  text-success: '#0c7e5a'        # --text-success
  warning: '#faca4a'             # --yellow-600 (fill, not text)
  text-warning: '#64511e'        # --text-warning
  danger: '#d42a2d'              # --destructive
  on-danger: '#ffffff'

typography:
  display:
    family: 'Inter, system-ui, sans-serif'
    weights: [700]
  body:
    family: 'Inter, system-ui, sans-serif'
    weights: [400, 500, 600, 700]
    opentype-features: ['tnum']
  mono:
    family: 'ui-monospace, SFMono-Regular, Menlo, monospace'
    weights: [400]
  scale:
    display:    { size: 48, weight: 700, lineHeight: 1.0,  family: display }
    h1:         { size: 36, weight: 700, lineHeight: 1.11, family: body }
    h2:         { size: 30, weight: 700, lineHeight: 1.2,  family: body }
    h3:         { size: 24, weight: 600, lineHeight: 1.33, family: body }
    h4:         { size: 20, weight: 600, lineHeight: 1.4,  family: body }
    body-large: { size: 18, weight: 400, lineHeight: 1.56, family: body }
    body:       { size: 16, weight: 400, lineHeight: 1.5,  family: body }
    body-small: { size: 14, weight: 400, lineHeight: 1.43, family: body }
    caption:    { size: 12, weight: 500, lineHeight: 1.33, family: body }

radius:
  sm: 4
  md: 8
  lg: 12
  xl: 16
  2xl: 24
  pill: 9999

spacing:
  base: 4
  scale: [0, 2, 4, 8, 12, 16, 20, 24, 32, 40, 48]

layout:
  sidebar-width: 256
  page-padding: '32 desktop, 16 mobile'
  section-gap: 32
  card-gap: '24 desktop, 20 mobile'
  card-padding: '16 compact (default), 20 comfortable'

shadows:
  xs: '0 1px 2px 0 rgb(0 0 0 / 0.05)'
  sm: '0 2px 4px 0 rgb(0 0 0 / 0.08)'
  md: '0 4px 8px 0 rgb(0 0 0 / 0.10)'
  lg: '0 8px 16px 0 rgb(0 0 0 / 0.12)'
  xl: '0 16px 32px -4px rgb(0 0 0 / 0.16)'

components:
  button-primary:
    backgroundColor: '#555cf3'
    textColor: '#ffffff'
    rounded: md
    height: 'compact 32 / 36 / 40 / 44 / 48, comfortable 36 / 40 / 44 / 48 / 56'
  button-plain:
    backgroundColor: '#ffffff'
    textColor: '#000000'
    border: '1px solid #d9e1e7'
    rounded: md
  button-outline:
    backgroundColor: '#ffffff'
    textColor: '#555cf3'
    border: '1px solid #555cf3'
    rounded: md
  card:
    backgroundColor: '#ffffff'
    border: '1px ring #f1f5f7'
    rounded: xl
    shadow: xs
  input:
    backgroundColor: '#ffffff'
    textColor: '#000000'
    border: '1px solid #d9e1e7'
    rounded: md
    height: 'compact 32 / 36 / 40, comfortable 36 / 44 / 52'
  badge:
    rounded: md
    height: '20 (sm), 24 (md)'
    font: 'Inter 600, 12 (sm) or 14 (md)'

motion:
  duration-instant: 80
  duration-fast: 150
  duration-base: 250
  duration-slow: 350
  duration-deliberate: 450
  duration-ambient: 700
  ease-entrance: 'cubic-bezier(0.22, 1, 0.36, 1)'
  ease-exit: 'cubic-bezier(0.4, 0, 1, 1)'
  ease-move: 'cubic-bezier(0.65, 0, 0.35, 1)'
  ease-overshoot: 'cubic-bezier(0.34, 1.35, 0.64, 1)'
  reduced-motion: 'animations are opt-in inside prefers-reduced-motion: no-preference'

breakpoints:
  mobile: 640
  tablet: 768
  desktop: 1024
  wide: 1280

accessibility:
  contrast-text-on-bg: 21.0
  contrast-text-on-brand: 4.99
  focus-ring: '1px border #555cf3 plus 2px outline #bbbefa, offset 0'
  reduced-motion-honored: true

dark-mode: 'a .dark class swaps token values'

colors-dark:
  bg: '#17181a'
  canvas: '#17181a'
  surface: '#1c1d20'
  muted: '#323438'
  border: '#323438'
  border-control: '#323438'
  input: '#6e6e70'
  text: '#ffffff'
  text-dim: '#d1d1d1'
  text-faint: '#a2a3a3'
  placeholder: '#949ead'
  brand: '#555cf3'
  on-brand: '#ffffff'
  ring: '#999df8'
  link: '#999df8'
  text-success: '#76e6c1'
  text-warning: '#fcdf92'
  danger: '#d42a2d'

lineage:
  summary: 'One vocabulary for design and code: the Figma library and the React package share component names and tokens. It builds on unstyled accessible primitives, a utility layer for token mapping, an outline icon set and a neutral sans.'
  influences:
    - name: 'Base UI'
      role: 'Unstyled component primitives under the React components'
      url: 'https://base-ui.com'
    - name: 'Tailwind CSS v4'
      role: 'Utility layer, type scale and token mapping'
      url: 'https://tailwindcss.com'
    - name: 'Lucide'
      role: 'Outline icon set'
      url: 'https://lucide.dev'
    - name: 'Inter'
      role: 'Typeface of the component system and documentation'
      url: 'https://rsms.me/inter/'
---

# WunderUI

Audited on 2026-12-20: https://wunderui.com/design.json, https://wunderui.com/DESIGN.md, https://wunderui.com/foundations/typography, https://github.com/wunder-ui/wunderui/blob/main/styles/wunderui.css and the component sources. Density: compact (default) with comfortable noted. Themes: light and dark. Scope: the Inter-based component system. The marketing homepage adds its own display faces for the wordmark and hero title, which are not part of these tokens.

## 1. Visual Theme & Atmosphere

WunderUI is a calm, data-dense system for SaaS dashboards, internal tools and AI interfaces. White cards sit on a near-white canvas (`#F9FBFC`), separated by hairlines rather than heavy shadows.

One indigo does the pointing. It marks the primary action, links, focus and the main chart series, so colour elsewhere can mean status or data.

Controls are compact by default and can be loosened with a comfortable density mode. Numbers line up in tabular figures.

**Key Characteristics**
- White cards, near-white canvas, 1 px hairlines
- One indigo accent (`#555CF3`)
- Inter everywhere in the component system
- 16 px card radius, 8 px control radius
- Compact density by default
- Tint badges for status
- Tokenised motion
- Light and dark from one token set

## 2. Color Palette & Roles

### Primary
- **Page** (`#F9FBFC`) → `--bg-page`: canvas behind cards
- **Card** (`#FFFFFF`) → `--card`: content surfaces
- **Text** (`#000000`) → `--foreground`: headings and values
- **Primary** (`#555CF3`) → `--primary`: the main action

### Brand & Dark
- **Brand** (`#555CF3`) → `--brand-600`
- **Brand hover** (`#444AC2`) → `--brand-700`
- **Brand pressed** (`#333792`) → `--brand-800`
- **Dark surface** (`#1C1D20`) → `--card` in dark mode

### Accent
- **Blue** (`#41BFF3`), **Purple** (`#B79DF5`), **Green** (`#48DDAD`): chart series 2–4 in light mode

### Interactive
- **Link** (`#555CF3`, hover `#444AC2`; dark `#999DF8`)
- **Focus** (border `#555CF3`, halo `#BBBEFA`)
- **Hover on neutral controls** (`#F9FBFC`), **pressed and selected** (`#F1F5F7`)
- **Disabled**: 40 % opacity

### Neutral Scale
- **Heading** `#000000`, **body** `#454648`, **caption** `#6E6E70`, **placeholder** `#5A7383`

### Surface & Borders
- **Muted** (`#F1F5F7`): code, tracks, selected rows
- **Card ring** (`#F1F5F7`)
- **Control and field border** (`#D9E1E7`)

### Shadow Colors
Neutral black only: 5 % at `xs`, 8 % at `sm`, up to 16 % at `xl`.

### Semantic
- **Success**: fill `#1AD598`, text `#0C7E5A`, tint `#E8FBF5` with `#10805B`
- **Warning**: fill `#FACA4A`, text `#64511E`, tint `#FFFAED` with `#64511E`
- **Danger**: fill `#D42A2D` with white, tint `#FEF1F4` with `#924756`
- **Info**: tint `#E7F7FE` with `#0B6990`

## 3. Typography Rules

### Font Family
- **Primary**: Inter, then `system-ui, sans-serif`. The package reads `--font-sans` from the host app.
- **Mono**: `ui-monospace, SFMono-Regular, Menlo, monospace`
- **OpenType**: `tnum` for numbers in KPIs, tables and charts

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | OT Features | Notes |
|---|---|---|---|---|---|---|---|
| Display | Inter | 48 | 700 | 48 | normal | — | page or marketing statement |
| H1 | Inter | 36 | 700 | 40 | normal | — | top heading |
| H2 | Inter | 30 | 700 | 36 | normal | — | section |
| H3 | Inter | 24 | 600 | 32 | normal | — | subsection |
| H4 | Inter | 20 | 600 | 28 | normal | — | card group |
| Body Large | Inter | 18 | 400 | 28 | normal | — | lead text |
| Body | Inter | 16 | 400 | 24 | normal | — | reading text |
| Body Small | Inter | 14 | 400 | 20 | normal | — | product UI default |
| Button label | Inter | 14 | 500 | 20 | normal | — | sm to lg buttons |
| Button label XL | Inter | 16 | 500 | 24 | normal | — | xl button |
| Field small | Inter | 13 | 400 | 18 | normal | — | small inputs, secondary labels |
| Caption | Inter | 12 | 500 | 16 | wide | — | uppercase captions |
| Badge | Inter | 12 | 600 | 16 | normal | — | status |
| Table number | Inter | 14 | 400 | 20 | normal | tnum | aligned figures |
| Micro | Inter | 11 | 400 | 16 | normal | — | captions, keyboard hints |
| Code | Mono | 13 | 400 | 20 | normal | — | code |

### Principles
- Product UI lives at 14 px
- Hierarchy comes from size and weight, not colour
- Buttons and field labels are medium, not bold
- Numbers that are compared use tabular figures
- Pick from the scale instead of adding sizes

## 4. Component Stylings

### Buttons
Radius 8 px, medium label, shadow `0 1px 1px rgba(16,24,40,0.05)`. Heights: compact 32 / 36 / 40 / 44 / 48, comfortable 36 / 40 / 44 / 48 / 56. Padding: compact 12 / 14 / 16 / 18 / 20. Pressed scales to 0.97; disabled is 40 % opacity.

| Variant | Background | Text | Border | Hover / Active | Use |
|---|---|---|---|---|---|
| Primary | `#555CF3` | `#FFFFFF` | same as fill | `#444AC2` / `#333792` | the one main action |
| Plain | `#FFFFFF` | `#000000` | `#D9E1E7` | `#F9FBFC` / `#F1F5F7` | everyday actions |
| Outline | `#FFFFFF` | `#555CF3` | `#555CF3` | indigo tint / `#F1F5F7` | secondary action with accent |
| Ghost | transparent | `#000000` | none | `#F9FBFC` / `#F1F5F7` | toolbars |
| Destructive | `#D42A2D` | `#FFFFFF` | same as fill | red-800 / red-900 | delete, revoke |

Further variants: `brand`, `gradient`, `dark`, `light`, `tint`, `link`.

### Cards
White, 1 px ring `#F1F5F7` with shadow `xs`, radius 16 px, padding 16 px (comfortable 20 px). `elevated` uses shadow `md` without ring, `outlined` the ring only. Inner corners stay concentric.

### Badges, Tags, Pills
Radius 8 px by default, pill optional. Height 20 or 24 px, semibold. Status uses a light tint with dark text of the same hue, always with a word.

### Inputs & Forms
White, border `#D9E1E7`, radius 8 px, padding 12 px. Heights: compact 32 / 36 / 40, comfortable 36 / 44 / 52. Hover darkens the border. Focus turns it indigo with a 2 px `#BBBEFA` halo. Invalid turns it red with a red halo. Disabled is 40 % opacity; read-only uses the muted ground. Label above with 8 px gap, helper below with 4 px.

### Navigation
Sidebar 256 px (docked, inset, floating or icon rail). Items are 36 px rows in compact density. Selected rows use `#F1F5F7`. Below 1024 px the sidebar becomes a drawer. A top bar offers static, sticky, hide-on-scroll and transparent modes.

## 5. Layout Principles

### Spacing System
4 px base; steps 2, 4, 8, 12, 16, 20, 24, 32, 40, 48.

### Grid & Container
Page padding 32 px desktop and 16 px mobile; 32 px top and 48 px bottom. Cards in a KPI row are 16 px apart, other cards 24 px (20 px on mobile). Sections are 32 px apart.

### Whitespace Philosophy
The gap inside a group is always smaller than the gap between groups.

### Section Cadence
Product screens keep one canvas colour; bordered headers and spacing separate sections.

## 6. Shapes & Radius Scale

| Tier | Radius | Use |
|---|---|---|
| Micro | 4 px | small indicators |
| Standard | 8 px | buttons, fields, badges |
| Large | 12 px | inner surfaces |
| Featured | 16 px | cards and panels |
| Extra | 24 px | large containers |
| Pill | 9999 px | segmented controls, optional badges |

Nested radii are concentric: inner radius plus the gap to the edge equals the outer radius.

## 7. Depth & Elevation

| Level | Treatment | Use |
|---|---|---|
| 0 | flat | canvas |
| 1 | 1 px ring plus `xs` | cards at rest |
| 2 | `sm` | raised controls |
| 3 | `md` | elevated cards, dropdowns |
| 4 | `lg` | popovers, panels |
| 5 | `xl` | dialogs |

**Shadow Philosophy.** Shadows are neutral and quiet. Borders carry structure; a stronger shadow means something floats.

## 8. Interaction & Motion

Durations: instant 80 ms, fast 150 ms, base 250 ms, slow 350 ms, deliberate 450 ms, ambient 700 ms. Curves: entrance `cubic-bezier(0.22, 1, 0.36, 1)`, exit `cubic-bezier(0.4, 0, 1, 1)`, move `cubic-bezier(0.65, 0, 0.35, 1)`, overshoot `cubic-bezier(0.34, 1.35, 0.64, 1)`.

- Button: colour change in 150 ms, pressed scale 0.97
- Overlays: fade with a short travel; exits are quicker than entrances
- Charts: enter over 1.1 s (0.8 s in dashboards); new data morphs without replaying
- Never `transition-all`, never a raw `ease-in-out`

**Reduced motion** is opt-in: animations run inside `prefers-reduced-motion: no-preference`; the still state is the default.

## 9. Accessibility & A11y

Ratios computed from the token values above. They cover these pairs only and are not a conformance claim for a whole page or product.

| Pair | Ratio | WCAG |
|---|---|---|
| `#000000` on `#FFFFFF` | 21.0 | AAA |
| `#454648` on `#FFFFFF` | 9.45 | AAA |
| `#6E6E70` on `#FFFFFF` / `#F1F5F7` | 5.09 / 4.64 | AA |
| `#5A7383` placeholder on `#FFFFFF` | 4.98 | AA |
| `#555CF3` link on `#FFFFFF` / `#F1F5F7` | 4.99 / 4.55 | AA |
| White on `#555CF3` | 4.99 | AA |
| White on `#D42A2D` | 5.04 | AA |
| `#10805B` on `#E8FBF5` | 4.59 | AA |
| Dark: `#A2A3A3` on `#1C1D20` | 6.66 | AA |
| Dark: `#999DF8` link on `#1C1D20` | 6.85 | AA |
| `#D9E1E7` border on `#FFFFFF` | 1.32 | below 3:1 |

**Known limit.** The light field and plain-button border is below the 3:1 non-text guideline. Where the border is the only cue for a control, use a stronger border token or add a visible label and fill.

- **Focus**: indigo border plus 2 px halo, offset 0; destructive controls use the red pair
- **ARIA**: Base UI supplies dialog, listbox, combobox, menu and tabs behaviour
- **Keyboard**: tab order follows reading order; arrow keys move inside composite widgets
- **Screen readers**: icon-only buttons need an `aria-label`; charts take one too
- **Colour**: status badges carry text, trends carry a direction mark
- **Motion**: see section 8

## 10. Responsive Behavior

| Breakpoint | Width | Change |
|---|---|---|
| base | < 640 | one column, 16 px page padding |
| sm | 640 | small two-up layouts |
| md | 768 | wider card padding where applicable |
| lg | 1024 | sidebar docks, 32 px page padding |
| xl | 1280 | wide dashboards |

**Touch targets.** Compact controls are 32–48 px; use comfortable density or `lg` sizes on touch-first screens.

**Collapsing strategy.** Sidebar becomes a drawer, card rows stack, segmented controls wrap, `DataTable` can show rows as cards, and tables inside cards go full bleed.

**Images.** Screenshots scale to their container and keep their aspect ratio.

## 11. Content & Voice

**Tone.** Plain, short and factual.

**Microcopy.** Buttons name the action (`Save changes`, `Invite member`). Errors say what happened and what to do. Confirmations name the object. Sentence case; no exclamation marks.

**Empty states.** What will appear, why it is empty, and one action.

**CTA verbs.** Save, Invite, Export, Delete, Approve; `Cancel` as the other choice. Avoid `OK` and `Submit`.

## 12. Dark Mode & Theming

A `.dark` class on `<html>` swaps token values. Background `#17181A`, cards `#1C1D20`, borders `#323438`, field border `#6E6E70`, text `#FFFFFF`, `#D1D1D1`, `#A2A3A3`. Primary stays `#555CF3` with white text; links and the ring use `#999DF8`. Tints become deep fills with light text. Rebrand by overriding `--primary` and the brand scale, not by restyling components. `data-density="comfortable"` is independent of the theme.

## 13. Lineage & Influences

One vocabulary for design and code: the Figma library and the React package share component names and tokens. The visual language is the neutral product-UI tradition: an outline icon set, a neutral sans and a utility type scale, with accessible unstyled primitives underneath. It rejects raw colour values in components and generic default motion.

- [Base UI](https://base-ui.com): component primitives
- [Tailwind CSS v4](https://tailwindcss.com): utilities, type scale, token mapping
- [Lucide](https://lucide.dev): icons
- [Inter](https://rsms.me/inter/): typeface

## 14. Do's and Don'ts

### Do
- Use semantic tokens such as `bg-card` and `text-text-secondary`
- Keep one primary button per view
- Use plain buttons for everyday actions
- Use component sizes so density keeps working
- Label status badges with words
- Use tabular figures for compared numbers
- Design empty, loading and error states
- Keep nested radii concentric

### Don't
- Hard-code hex values in components
- Write your own `dark:` colours
- Hard-code control heights
- Use `transition-all`
- Fade in the page headline
- Mix two icon sets on one surface
- Rely on colour alone
- Let tables scroll sideways on phones without a card view

## 15. Agent Prompt Guide

### Quick Color Reference
- Page: `#F9FBFC`
- Card: `#FFFFFF`
- Text: `#000000`
- Body text: `#454648`
- Meta text: `#6E6E70`
- Primary: `#555CF3`
- Card ring: `#F1F5F7`
- Control border: `#D9E1E7`
- Focus halo: `#BBBEFA`
- Success text: `#0C7E5A`
- Danger: `#D42A2D`

### Example Component Prompts
- "Create a settings card: white, 16 px radius, 1 px #F1F5F7 ring, 16 px padding, a 20 px semibold title, two labelled inputs (36 px, #D9E1E7 border, 8 px radius) and a right-aligned plain Cancel and indigo Save changes button, with hover, focus and disabled states."
- "Design a KPI row of four cards, 16 px apart, each with a 14 px label, a 30 px bold tabular value and a tint trend badge with an arrow; stack to one column below 640 px."
- "Build a data table in a card with search, sort, row selection and pagination, a loading skeleton, an empty state with one action and an error state with retry."
- "Create an agent approval card: what the agent wants to do, a risk badge, a plain Reject and an indigo Approve button, and a disabled state while the decision is sent."
- "Design a sign-in card: 48 px top and bottom padding, 40 px sides, email and password fields, one indigo button, visible focus on every control, light and dark."

### Iteration Guide
1. Replace raw colours with tokens
2. Reduce to one primary button
3. Check spacing against the 4 px steps
4. Make inner radii concentric
5. Add hover, focus, disabled, loading, empty and error states
6. Test at 390 px and in dark mode
7. Measure contrast for any new pair

**What needs a license.** The guidance above works with any stack. Installing WunderUI is optional: the Free components are MIT (https://github.com/wunder-ui/wunderui), and the npm package `@wunderui/react` contains those only. Charts, KPI cards such as `MetricCard`, `DataTable` / `DataGrid`, the app layout and navigation, and the AI and agent components need WunderUI Core or Pro. UI block and template source need WunderUI Pro. Agents can read https://wunderui.com/DESIGN.md and https://wunderui.com/design.json, or use `npx -y wunderui-mcp`.
