# RASX App Visual System

## Contents

1. Design thesis
2. Visual tokens
3. Console shell
4. Component grammar
5. Apple-design composition
6. Responsive and accessible behavior
7. Review checklist

## Design Thesis

Build a dark, dense operator surface that communicates live system state at a glance. Borrow the X Developer Console's black canvas, compact navigation, crisp dividers, practical typography, and data-first hierarchy without copying its branding, exact layout, icons, or trade dress.

The intended feeling is calm control:

- dense, not cramped;
- technical, not cyberpunk;
- dark, not muddy;
- alive, not animated for its own sake;
- agent-capable, but human-operated;
- polished through feedback and typography, not ornamental effects.

Use [Basecoat UI](basecoat.md) as the greenfield component foundation. Public-facing SEO/comparison products may use an accessible light or neutral theme; the dark operator shell is an operator default, not a universal product requirement. Marketing surfaces may use radar atmosphere and stronger gradients. Authenticated app surfaces should be flatter, quieter, and optimized for repeated daily use.

## Visual Tokens

Start with the host project's tokens. For a new console, use this baseline and tune contrast with real content:

```css
:root {
  --radius: 0.25rem;
  --rasx-radius-flat: 0;
  --rasx-radius-control: 0.25rem;
  --rasx-radius-panel: 0.25rem;
  --rasx-radius-max: 0.375rem;
  --bg: #000000;
  --bg-raised: #080808;
  --surface: #111111;
  --surface-2: #1d1d1d;
  --surface-hover: #262626;
  --line: #2f3336;
  --line-strong: #3a3f44;
  --text: #f7f9f9;
  --muted: #71767b;
  --soft: #aab8c2;
  --active: #00ba7c;
  --active-strong: #008f65;
  --info: #1d9bf0;
  --warning: #ffd400;
  --danger: #f4212e;
  --shadow: rgba(0, 0, 0, .56);
  --font-sans: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  --font-mono: ui-monospace, "SFMono-Regular", Menlo, monospace;
}
```

Use color semantically:

- Green means active, connected, approved, healthy, or successful.
- Cyan/blue means information, analysis, selection, or a secondary action.
- Amber means waiting, review, caution, or degraded operation.
- Red means destructive, failed, blocked, or lost.
- Neutral gray carries structure and inactive state.

Do not use the status colors as ambient decoration. A green glow should indicate something genuinely live or selected.

## Console Shell

Use a stable three-region shell on desktop:

```text
┌──────────────── fixed top bar ─────────────────┐
│ brand       search / command       account     │
├────────────┬────────────────────────────────────┤
│ collapsible│ page command / status              │
│ side nav   │ metrics / filters                   │
│            │ primary workspace                   │
│            │ contextual detail or agent panel    │
└────────────┴────────────────────────────────────┘
```

Baseline dimensions:

- top bar: about `4.5rem` high;
- side navigation: `14–15rem` expanded and `4.5–5rem` collapsed;
- page padding: `1.25–1.75rem`;
- panel radius: `0–4px` typical, `6px` maximum for ordinary panels; adjoining regions and data grids are square;
- compact control height: `2.25–2.75rem`;
- gap rhythm: `0.5rem`, `0.75rem`, `1rem`, `1.5rem`.

Keep structural chrome mostly opaque. Reserve translucency and blur for floating popovers, sheets, and contextual layers where material separation helps. Avoid stacking glass surfaces.

The main workspace should answer immediately:

1. Where am I?
2. What is the system doing?
3. What needs my attention?
4. What is the safest next action?

## Typography

Default to the platform system stack for a new product. Preserve an established product face when it is already part of the design system.

- Use `0.95–1rem` body text for repeated operator reading.
- Use `0.75–0.85rem` for metadata, never below a legible minimum merely to create density.
- Use weight and contrast before increasing size.
- Tighten large headings slightly; keep body tracking near zero; add modest positive tracking only to uppercase micro-labels.
- Use mono for IDs, commands, timestamps, credit counts, and machine values—not for prose.
- Keep numerical columns tabular with `font-variant-numeric: tabular-nums`.

## Component Grammar

### Page command header

Combine a direct title, one-sentence operational context, visible system status, and no more than two prominent actions. On data-heavy pages, keep the header compact; do not turn every console page into a marketing hero.

### Navigation

Group links by operator job, not implementation module. Show the active route with shape, contrast, and a slim semantic accent. Provide accessible names and tooltips when collapsed. Persist a user's collapse preference locally when appropriate.

### Search and command entry

Use a prominent near-square field in the top bar when cross-product search or command access exists. Do not render a fake enabled input. If a feature is not implemented, mark it disabled and avoid implying functionality.

### Metric tiles

Use a short uppercase label, a dominant value, and one line of context. Every metric must answer a decision. Avoid vanity totals without a trend, threshold, or next action.

### Data rows and tables

Favor aligned rows over isolated cards when users must compare repeated fields. Use cards when each item has a distinct action set or narrative context. Keep headers sticky only when they remain useful during scroll.

### Filters

Use a segmented control for mutually exclusive views and compact rectangular chips for composable filters. Reflect active state with background, contrast, and `aria-selected`/`aria-current`, not color alone.

### Pipeline and workflow state

Give each stage a stable label and semantic meaning. Show counts and empty states. If drag-and-drop exists, also provide keyboard or button-based movement. Persist first, then reconcile the surface; show saving and failure states in the affected lane or card.

### Detail and approval panels

Keep source evidence, generated suggestions, and the human approval action visually distinct. Never let an AI draft look already sent. Label generated, edited, approved, scheduled, and sent states explicitly.

### Popovers and sheets

Anchor the surface to its trigger. Enter and exit along the same path. Keep focus within modal tasks and return focus to the trigger on close. Use a scrim only for blocking work; use a floating material without a scrim for parallel context.

### Toasts

Use toasts for completion or background results, not as the only record of important state. Include a clear destination when the result belongs elsewhere. Make dismissal reachable by keyboard and screen reader.

### Empty, loading, and error states

- Empty: explain what belongs here and give one relevant action.
- Loading: preserve layout and identify what is running.
- Error: state what failed, whether data was saved, and how to recover.
- Permission: explain the missing capability without leaking protected data.

## Apple-Design Composition

Apply `$apple-design` as the interaction layer.

### Immediate response

Show pressed state on pointer-down with `:active` or equivalent. Update inline status as soon as a request starts. Do not delay feedback until the server response returns.

```css
.control {
  transition: background-color 120ms ease-out,
              border-color 120ms ease-out,
              transform 100ms ease-out;
}
.control:active { transform: scale(.98); }
```

### Motion selection

- Use no motion when state change is already obvious.
- Use short opacity/transform transitions for hover, disclosure, and non-gesture state changes.
- Use a critically damped spring for a surface the user directly manipulates.
- Preserve live position and velocity when a gesture is interrupted or released.
- Reserve bounce for momentum-driven gestures, never routine menus or success states.

Never disable input while a transition finishes.

### Spatial consistency

Open menus and panels from their trigger. Close them back toward the same source. When HTMX replaces a region, avoid large unrelated movement; preserve scroll and focus unless navigation intentionally changes context.

### Material hierarchy

Use subtle blur and translucency for floating layers, not every card. Increase material weight with surface size. Ensure text over a translucent surface remains high contrast. Under reduced transparency, switch to a near-solid background and remove blur.

### Agency and responsibility

Prefer undo for recoverable local actions. Confirm only destructive, irreversible, costly, or externally visible actions. Preview public posts, emails, billing operations, and bulk mutations before commit.

### Reduced preferences

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    scroll-behavior: auto !important;
    animation-duration: .01ms !important;
    animation-iteration-count: 1 !important;
  }
  .gesture-surface { transform: none; }
}

@media (prefers-reduced-transparency: reduce) {
  .floating-material {
    background: #111;
    backdrop-filter: none;
  }
}

@media (prefers-contrast: more) {
  :root { --line: #69727d; --muted: #aab8c2; }
}
```

Do not remove useful status feedback under reduced motion. Replace movement with a short cross-fade, contrast change, or static state.

## Responsive and Accessible Behavior

- Collapse the side navigation below the desktop breakpoint; do not merely squeeze labels.
- Let toolbars wrap or move secondary actions into a labeled menu.
- Turn wide comparison tables into horizontally scrollable regions with visible affordance or into deliberate stacked rows.
- Preserve minimum touch targets around `44px` on touch layouts.
- Make all states perceivable without color alone.
- Use visible `:focus-visible` rings with sufficient contrast.
- Associate loading indicators and errors with the affected region using live-region semantics where useful.
- Verify zoom at 200%, keyboard-only operation, and reflow around `320px` wide.

## Avoid

- generic purple gradients, centered hero-plus-three-cards layouts, robot imagery, and decorative AI sparkles;
- neon grids, scanlines, and glow on authenticated work surfaces;
- decorative pills and large rounded cards; use square structural regions, 2–4px controls, 4px panels and at most 6px for ordinary surfaces; genuine circular indicators and avatars are exceptions;
- animated counters, pulsing status that is not live, or looping motion competing with work;
- icon-only controls without accessible names;
- low-contrast gray text justified as an aesthetic;
- copying X labels, logos, proprietary illustrations, or exact page composition.

## Review Checklist

- Can the operator identify current status and next action in five seconds?
- Do Basecoat component styles follow shared near-square geometry, including mobile/HTMX states?
- Does every accent color carry a stable meaning?
- Is repeated information aligned for comparison?
- Does interaction feedback begin immediately?
- Are gesture-driven animations interruptible and velocity-aware?
- Do enter and exit paths share an origin?
- Are motion, transparency, and contrast preferences supported?
- Can every action be completed with a keyboard?
- Are generated and externally committed states unmistakably different?
- Does the result feel like a focused tool rather than a themed dashboard kit?

## Pattern Ancestry

The framework was extracted from a production dark operator console with a fixed top bar, collapsible grouped navigation, profile menu, background-result toast, pipeline board, semantic status tokens, and bounded HTMX swaps. Recreate the principles with the host application's content and identity; do not depend on the source product's files or branding.
