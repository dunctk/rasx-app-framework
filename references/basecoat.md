# Basecoat UI and restrained geometry

RASX greenfield UI default: [Basecoat UI](https://basecoatui.com/) (semantic HTML, Tailwind CSS, small vanilla-JS component controllers), rendered by Askama and enhanced with HTMX. It is not a React library or a reason to introduce a SPA. Existing applications should migrate incrementally, not replace functioning markup wholesale.

## Build and delivery

- Follow the installed release's [installation](https://basecoatui.com/installation/) and [customization](https://basecoatui.com/customization/) docs; pin package/tool versions and lockfiles. Basecoat 1.x example (choose one style pack):
  ```css
  @import "tailwindcss";
  @import "basecoat-css/vega";
  @import "./rasx-theme.css";
  ```
- Tailwind/Basecoat can be built in a separate build step, with compiled/fingerprinted CSS and optional minimal JS served by Axum. No Node process or third-party CDN required at runtime; do not use Tailwind's browser CDN in production. A pinned precompiled distribution may be served locally if it meets the project needs. Ensure template and Rust class strings used by Tailwind are discoverable; do not construct undiscoverable dynamic classes.
- Use Basecoat's documented semantic markup for buttons, fields, native selects, cards, tables, tabs, dialogs, popovers, menus and other primitives. Adapt examples to Askama rather than importing Jinja macros verbatim. Keep business logic and initial useful content on the server. Use documented root classes/attributes for the installed version (1.x uses data-variant and data-size).
- Load Basecoat runtime once and only interactive controllers needed by the page (or a pinned bundle when justified). It initializes newly inserted DOM; verify real HTMX swaps. When manual insertion needs initialization use documented initAll; on restored HTMX history use the documented forced reinitialization only where necessary, since it resets transient state. Do not initialize duplicate controllers or put global scripts in returned fragments. Test keyboard, focus, back/forward, Escape, reduced motion and error recovery.
- Theme in one place after Basecoat. Choose one style pack, or the styleless base with a custom style pack if a full custom look is required. Do not stack conflicting style packs or override generated bundles wholesale.

## Corner geometry

Default to near-square, crisp geometry. Structural page regions, table rows, comparison grids and adjoining panels: 0px. Compact controls, input fields, tabs and rectangular badges: 2–4px. Cards, dialogs and floating panels: 4px; maximum 6px only where justified by the component. Circles for genuine avatars, status dots, radio controls or circular indicators; functional switches may keep their necessary silhouette. No decorative pills, giant rounded cards, or rounded-everything aesthetic.

Use shared tokens (example project-level values):
```css
:root {
  --radius: 0.25rem;
  --rasx-radius-flat: 0;
  --rasx-radius-control: 0.25rem;
  --rasx-radius-panel: 0.25rem;
  --rasx-radius-max: 0.375rem;
}
```
Apply to actual component selectors/style-pack radius utilities as needed; setting one token alone does not guarantee every component respects the cap. Inspect computed styles in desktop/mobile browser; avoid global border-radius overrides that break switches, dots or native controls. Preserve readable spacing and 44px touch targets regardless of radius. For public comparison/SEO sites, default to accessible content-first light/neutral or established brand theme (optional dark mode); the dark operator console shell is not mandatory for consumer-facing pages.

See [visual system](visual-system.md) and [Rust architecture](rust-htmx-sqlite.md).
