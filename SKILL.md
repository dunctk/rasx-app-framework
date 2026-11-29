---
name: rasx-app-framework
description: Design, build, or review dense dark operator applications using Rust, Axum, Askama, HTMX, SeaORM, SQLite in WAL mode, and Basecoat UI. Use for SaaS dashboards, internal tools, admin consoles, signal-monitoring products, server-rendered CRUD workflows, HTMX fragment interactions, SQLite-backed Axum architecture, or interfaces described as X Developer Console-inspired with Apple-like feedback, motion, materials, typography, and accessibility.
---

# RASX App Framework

Build calm, high-density web applications that feel immediate without becoming JavaScript-heavy SPAs. Use Rust + Axum + SQLite + htmX as the spine, with Askama for typed HTML and SeaORM for persistence. Use Basecoat UI (Tailwind + semantic HTML and minimal vanilla JavaScript) for new UI components; prefer square or subtly rounded corners, not pill-heavy layouts. Public content-first sites may use a light/neutral theme rather than the dark operator shell.

## Compose with Apple Design

Invoke `$apple-design` before making UI, motion, typography, material, or interaction decisions. Read its `SKILL.md` completely and treat it as the interaction-quality layer for this skill.

Use the two skills together:

- Let this skill define the console layout, visual tokens, server-rendered architecture, and HTMX boundaries.
- Let `$apple-design` define response, direct manipulation, interruptibility, spatial consistency, material hierarchy, type craft, reduced-motion behavior, and user agency.
- Resolve conflicts in favor of clarity, accessibility, and the host project's established design system. Do not add glass, animation, or gestures unless they improve comprehension.

If `$apple-design` is unavailable, state that briefly and use the fallback Apple-derived constraints in [references/visual-system.md](references/visual-system.md).

## Load the Right References

- Read [references/basecoat.md](references/basecoat.md) for all new UI and Basecoat integration, theme tokens, corner geometry, static asset build and HTMX lifecycle.
- Read [references/visual-system.md](references/visual-system.md) for any UI build, redesign, component, CSS, interaction, or design review.
- Read [references/rust-htmx-sqlite.md](references/rust-htmx-sqlite.md) for any Axum, Askama, HTMX, SeaORM, SQLite, schema, handler, or persistence work.
- Use `assets/style-showcase.html` as a concrete visual specimen when a build benefits from a starting point. Adapt its grammar to the host product; do not copy it as a fixed template.
- Read both for full-stack features. Do not load a reference that the task does not need.

## Establish the Contract

Before editing, inspect the repository's `AGENTS.md`, existing route/state conventions, templates, CSS tokens, entities, migrations, and tests. Preserve stronger local rules.

Define the feature in one sentence:

`An operator can <action> on <record> and immediately see <state change>, with <approval or recovery path>.`

Then identify:

- the primary record and tenant boundary;
- the states and allowed transitions;
- the full-page route and any fragment routes;
- the stable DOM target HTMX will replace;
- the empty, loading, success, validation, error, and permission states;
- whether the action is reversible, destructive, or externally visible.

Do not begin with visual decoration. Begin with operator intent and visible system state.

## Choose the Delivery Shape

Prefer this baseline:

1. Render the first useful view on the server with Askama.
2. Use normal links and forms for navigation and coarse actions.
3. Add HTMX for bounded fragment swaps, inline mutations, filters, polling, and lightweight progressive disclosure.
4. Add small JavaScript only for behavior HTMX cannot express cleanly, such as drag state, local navigation preferences, keyboard shortcuts, or an interruptible gesture.
5. Add a JSON API only for external clients, extensions, agents, or genuinely programmatic consumers.

Do not introduce a SPA framework merely to obtain local interactivity.

## Build in Vertical Slices

Implement one complete operator action at a time:

1. Model the record and event/audit trail.
2. Add or update the SeaORM entity and migration.
3. Implement tenant-scoped queries and a short transaction for the mutation.
4. Add the Axum handler and typed Askama view model.
5. Render the full-page state.
6. Extract a self-contained fragment and wire its HTMX request.
7. Style it with Basecoat primitives, existing tokens, restrained corner radius and explicit status semantics.
8. Add immediate feedback, keyboard/focus behavior, and reduced-motion handling.
9. Test the persistence, handler, rendered state, and fragment replacement.

Keep templates declarative. Prepare display strings, permissions, status classes, and conditional flags in Rust rather than embedding business logic in HTML.

## Protect the Data Path

- Centralize runtime database resolution and connection setup. Do not let binaries or workers invent their own database rules.
- Enable WAL, foreign keys, a busy timeout, and an intentional synchronous mode for SQLite. Verify connection-scoped PRAGMAs across the pool.
- Keep write transactions short. WAL improves reader/writer overlap; it does not make SQLite a multi-writer database.
- Scope every tenant-owned read and write by tenant/account ID, including secondary lookup and update paths.
- Use migrations and indexes for schema evolution. Make startup initialization idempotent only where the host project already relies on it.
- Record meaningful workflow transitions as append-only events when operators need attribution, auditability, or recovery.
- Use a disposable SQLite database for tests. Never seed fake rows into a real local or production store without explicit permission.

## Protect the Interaction Path

- Make status visible in the surface it affects; do not hide progress in a global toast alone.
- Respond on press, preserve focus, and keep common actions within one clear interaction.
- Make HTMX swaps replace stable, self-contained containers. Retain the target ID in the returned root when using `outerHTML`.
- Keep destructive and externally visible actions human-approved. Preview irreversible output and provide undo where practical.
- Use motion to explain origin, destination, and state change. Keep gesture-driven motion interruptible; use restrained CSS transitions for ordinary hover/focus feedback.
- Provide equivalent reduced-motion, reduced-transparency, and higher-contrast states.

## Verify the Result

Run the repository's formatter, targeted tests, full test or check command in proportion to risk, and template compilation. For UI work, inspect the rendered page at desktop and narrow widths and test the actual HTMX interaction rather than only the initial HTML.

Reject the result if any of these are true:

- new components bypass Basecoat without a documented reason, or ordinary surfaces use large radii/pill shapes instead of the shared geometry;
- Basecoat controllers duplicate on HTMX swaps or restored history;
- the UI looks polished but does not expose current system state;
- the feature works only with JavaScript when a normal form or link could provide a fallback;
- a fragment swap loses its target, focus, event bindings, or accessible name;
- green, cyan, amber, or red are used decoratively instead of semantically;
- a pooled SQLite connection can bypass foreign keys or busy-timeout configuration;
- a mutation can cross tenant boundaries;
- motion blocks input, cannot be interrupted when gesture-driven, or ignores user preferences;
- the design copies X branding or trade dress instead of borrowing its console density and hierarchy.

Extract reusable patterns from the host application. Do not copy its business rules, client data, secrets, or proprietary brand assets into another project.
