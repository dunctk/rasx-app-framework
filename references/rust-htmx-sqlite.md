# Rust, HTMX, and SQLite Architecture

## Contents

1. Stack contract
2. Suggested structure
3. Axum state and routes
4. Askama view models
5. HTMX boundaries
6. SeaORM entities and tenant safety
7. SQLite WAL operations
8. Mutations and event history
9. Error, security, and observability
10. Testing and verification

## Stack Contract

Use the stack as a coherent server-rendered system:

- **Axum** owns routing, extraction, middleware, authentication, and response semantics.
- **Askama** compiles typed view models into escaped HTML.
- **HTMX** requests and replaces bounded server-rendered fragments.
- **SeaORM** models records, relationships, typed queries, and transactions.
- **SQLite in WAL mode** provides a small operational database with concurrent readers and serialized writes.
- **Basecoat UI / Tailwind** supplies semantic HTML component markup, shared style tokens and only necessary vanilla-JS controllers. Build and self-host CSS/JS assets; see [Basecoat reference](basecoat.md). No Node runtime is required.
- **Small JavaScript** handles local preferences, keyboard commands, drag behavior, or advanced gesture mechanics.

Do not duplicate domain rules across handlers, templates, and JavaScript. Keep invariants in Rust and the database.

## Suggested Structure

Adapt to the host repository rather than reorganizing it unnecessarily. For a new bounded module, prefer:

```text
src/
  database.rs          runtime path, pool, PRAGMAs, diagnostics
  feature/
    mod.rs             route composition and public exports
    state.rs           shared dependencies and config
    auth.rs            operator/API extractors and tenant context
    pages.rs           full-page handlers
    fragments.rs       HTMX fragment handlers
    api.rs             JSON endpoints for external consumers
    service.rs         transitions and domain operations
    templates.rs       typed Askama view models
    entities/          SeaORM entities and relations
templates/feature/
  base.html
  records.html
  _records_fragment.html
static/
  app.css              compiled Basecoat/Tailwind/theme
  htmx.min.js
  basecoat.js          pinned optional component runtime
```

Split files when a module becomes hard to scan; do not centralize thousands of lines of unrelated handlers in one file.

## Axum State and Routes

Prefer typed application state:

```rust
#[derive(Clone)]
pub struct AppState {
    pub db: sea_orm::DatabaseConnection,
    pub http: reqwest::Client,
    pub config: std::sync::Arc<AppConfig>,
}
```

Compose routes by delivery type:

```rust
pub fn router() -> axum::Router<AppState> {
    use axum::routing::{get, post};

    let pages = axum::Router::new()
        .route("/records", get(pages::records))
        .route("/records/fragment", get(fragments::records))
        .route("/records/{id}/advance", post(fragments::advance));

    let api = axum::Router::new()
        .route("/records", get(api::list).post(api::create));

    axum::Router::new().merge(pages).nest("/api", api)
}
```

Use `State`, `FromRef`, or extension-based request context when the router permits it. In an existing application with incompatible nested router state types, follow the established adapter pattern; a process-global `OnceLock` is a compatibility mechanism, not the default architecture for a new project.

Keep authentication extractors responsible for producing an operator or API principal with tenant identity. Handlers should not repeatedly parse cookies or tokens.

## Askama View Models

Create small display models rather than passing persistence models directly to templates:

```rust
#[derive(Clone)]
pub struct RecordRow {
    pub id: i32,
    pub title: String,
    pub status_label: String,
    pub status_class: String,
    pub updated_label: String,
    pub can_advance: bool,
}

#[derive(askama::Template)]
#[template(path = "feature/_records_fragment.html")]
pub struct RecordsFragmentTemplate {
    pub records: Vec<RecordRow>,
    pub active_filter: String,
}
```

Compute permissions, time labels, status classes, and display text in Rust. Askama should choose markup, not decide domain policy.

Use template macros for truly repeated markup. Prefer a dedicated fragment template when the fragment is an independent HTMX response.

## HTMX Boundaries

Choose fragments around stable operator tasks, not arbitrary DOM depth. Good fragment boundaries include a filtered table, a pipeline board, a settings panel, a row with inline editing, or a scan-status region.

Example:

```html
<section id="records-region" aria-live="polite">
  <nav aria-label="Record filter">
    <button
      hx-get="/records/fragment?status=open"
      hx-target="#records-region"
      hx-swap="outerHTML">
      Open
    </button>
  </nav>
  <!-- rows -->
</section>
```

For `outerHTML`, return the target root with the same stable ID. For `innerHTML`, ensure the outer container owns the loading, error, and accessibility semantics.

Follow these rules:

- Make a normal link or form the baseline when practical.
- Use a real HTTP method for the mutation.
- Return the smallest complete fragment that leaves the page internally consistent.
- Put an `hx-indicator` near the region doing work and expose busy state to assistive technology.
- Preserve or deliberately restore focus after replacement.
- Use `hx-confirm` only as a minimal safeguard; prefer a richer preview for expensive, destructive, bulk, or public actions.
- Avoid firing state-changing work from `GET`.
- Avoid out-of-band swaps until a single response truly must update multiple distant regions.
- Keep fragment endpoints independently testable.
- Verify Basecoat initialization after swaps and history restore using the pinned release's documented lifecycle; no duplicated handlers or runtime script in fragments.

For a successful full-page form, redirect with a Post/Redirect/Get flow. For an HTMX mutation, return the updated fragment or use an intentional redirect header. Render validation errors next to the fields and preserve submitted values.

## SeaORM Entities and Tenant Safety

Model tenant ownership explicitly on every tenant-owned root and on event tables where direct audit queries matter:

```rust
#[derive(Clone, Debug, PartialEq, Eq, sea_orm::DeriveEntityModel)]
#[sea_orm(table_name = "record")]
pub struct Model {
    #[sea_orm(primary_key)]
    pub id: i32,
    #[sea_orm(indexed)]
    pub account_id: i32,
    pub title: String,
    pub status: String,
    pub created_at: sea_orm::prelude::DateTimeUtc,
    pub updated_at: sea_orm::prelude::DateTimeUtc,
}
```

Every direct record query must combine identity and tenant scope:

```rust
let record = record::Entity::find()
    .filter(record::Column::Id.eq(id))
    .filter(record::Column::AccountId.eq(operator.account_id))
    .one(&state.db)
    .await?;
```

Apply the same scope to `UPDATE`, `DELETE`, relationship lookup, batch operations, exports, and background jobs. Never fetch by ID and assume a later permission check will always run.

Use database constraints for invariants that must survive every code path:

- foreign keys for ownership and relationships;
- unique composite indexes for tenant-local identity or idempotency keys;
- check constraints or validated transition code for bounded status values;
- indexes beginning with `account_id` for common tenant-scoped filters.

Prefer explicit migrations for greenfield work. Do not generate SQLite DDL by blindly rewriting PostgreSQL SQL. If the host project has legacy startup initialization, preserve its compatibility path while moving new schema changes toward reviewed, idempotent migrations.

## SQLite WAL Operations

Centralize database URL/path resolution and connection configuration. A typical connection setup includes:

```rust
use sea_orm::{ConnectOptions, ConnectionTrait, Database, DbBackend, Statement};
use std::time::Duration;

pub async fn connect(url: &str) -> anyhow::Result<sea_orm::DatabaseConnection> {
    let mut options = ConnectOptions::new(url.to_owned());
    options
        .max_connections(10)
        .min_connections(1)
        .connect_timeout(Duration::from_secs(10))
        .acquire_timeout(Duration::from_secs(10))
        .sqlx_logging(false);

    let db = Database::connect(options).await?;
    for pragma in [
        "PRAGMA journal_mode=WAL",
        "PRAGMA synchronous=NORMAL",
        "PRAGMA foreign_keys=ON",
        "PRAGMA busy_timeout=5000",
    ] {
        db.execute(Statement::from_string(DbBackend::Sqlite, pragma)).await?;
    }
    Ok(db)
}
```

Treat the snippet as a baseline, not proof that every pooled connection is configured. `foreign_keys` and `busy_timeout` are connection-scoped. Use the driver's per-connection initialization facility where available, or otherwise verify behavior across acquired connections and keep the pool intentional. `journal_mode=WAL` persists at the database-file level after it is set.

Operational rules:

- Create the parent directory before opening a file with create mode.
- Log the resolved path and safe diagnostics, never credentials.
- Use one runtime resolution function across the web process, workers, scanners, and command-line tools.
- Keep transactions short and never hold a write transaction across a network request.
- Expect one writer at a time. Use a bounded queue or retry policy for write-heavy background work.
- Add indexes before increasing pool size to treat latency.
- Monitor `database is locked` errors, transaction duration, WAL size, and disk availability.
- Use the SQLite backup API or an operationally sound checkpoint-and-copy procedure. Do not assume copying only the main `.sqlite` file captures uncheckpointed WAL data.
- Place production files on persistent local storage suited to SQLite locking; do not casually put the live database on a network filesystem.

Choose `synchronous=FULL` when the durability requirement outweighs the extra write latency. Document the choice rather than treating `NORMAL` as universal.

## Mutations and Event History

Put state transitions in a service function and transact the current record plus its event:

```text
begin transaction
  load tenant-scoped current record
  validate actor, current state, and target state
  update current record and updated_at
  append transition event with actor and timestamp
commit
return a fresh display model
```

Use event rows for workflow history, attribution, billing/credit debits, external sync attempts, and actions that need replay or explanation. Include an idempotency key for retried external or background operations.

Do not call a third-party API while holding the SQLite write transaction. Persist intent, commit, perform the call, then record the result in a second short transaction.

## Error, Security, and Observability

- Map not-found and not-authorized deliberately; avoid leaking cross-tenant existence.
- Keep Askama auto-escaping enabled. Sanitize separately when intentionally rendering user-controlled HTML.
- Protect cookie-authenticated mutations against CSRF according to the host application's strategy.
- Validate all form and JSON inputs in Rust, including bounded strings and enumerated status values.
- Use structured logs with request/action ID, tenant ID, route, duration, and outcome. Do not log tokens, secrets, full private content, or raw credentials.
- Expose health diagnostics for the resolved database path, file existence, parent writability, and configuration warnings without exposing sensitive values.
- For external actions, display queued, running, succeeded, failed, and retryable states in the operator UI.

## Testing and Verification

Use a disposable SQLite file under the test temp directory. Do not point tests at the normal local database.

Test at four levels:

1. **Database:** migrations, constraints, relations, tenant filters, transitions, and concurrent read/write behavior.
2. **Handler:** authentication, status codes, redirects, validation, and cross-tenant denial.
3. **Template:** full-page compilation, fragment root ID, empty/error states, escaped user content, and accessible labels.
4. **Browser:** real HTMX swaps, loading state, focus behavior, back/forward navigation, narrow layout, and failure recovery.

Minimum verification for Rust changes:

```bash
cargo fmt --check
cargo check --all-targets
cargo test relevant_test_name
```

Run the full suite when the change affects shared database setup, authentication, routing, migrations, or common templates.

## Pattern Ancestry

The framework was extracted from a production Axum application that uses one runtime SQLite resolver, SeaORM connection configuration, separate HTML and JSON routes, cloneable state, typed Askama view models, tenant-owned records, transition history, and stable outer HTMX fragment replacement.

Treat these as tested ancestry, not unquestioned greenfield defaults. Prefer typed router state and migrations where a new architecture does not need compatibility patterns from an existing application.
