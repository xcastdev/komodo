# FORK LEDGER — Registry Track

**Branch:** `feat/registry` → merges into `main`
**Purpose:** zot-backed container registry management as a self-contained bolt-on module.

This file is the authoritative list of every **upstream file** this track modifies. When an
upstream merge conflicts, check this list first: if the conflicting file is here, it's one of
our integration seams. If it isn't, the conflict is unrelated to this track.

---

## Scope boundary

This track owns registry functionality **only**. It deliberately does NOT touch:

- Theme system, `mogh_ui` aliasing, or `ThemeProvider` — owned by `feat/ui-theme`
- `ui/vite.config.ts`, `ui/tsconfig.json`, `ui/src/main.tsx` — owned by `feat/ui-theme`
- Shared UI component restyling (`Section`, `Page`, `DataTable`, …) — owned by `feat/ui-theme`
- Komodo's permission system (`bin/core/src/permission.rs`) — unchanged, by design
- `lib/database/src/lib.rs` — unchanged; we use the public `db` handle instead

Registry UI pages import from `mogh_ui` exactly like every existing Komodo page. When
`feat/ui-theme` later aliases `mogh_ui` to its own shim, these pages are re-skinned
automatically with **zero edits here**. The two tracks require no coordination and merge
in either order.

---

## Upstream touchpoints — 7 files, ~15 lines

| # | File | Change | Lines | Upstream churn |
|---|---|---|---|---|
| 1 | `bin/core/src/main.rs` | `mod registry;` — inserted alphabetically among the existing `mod` decls (after `mod resource;`, ~line 23) | 1 | LOW |
| 2 | `bin/core/src/api/mod.rs` | `.nest("/registry", crate::registry::router())` in the `app()` nest chain (~line 37) | 1 | LOW |
| 3 | `client/core/rs/src/entities/mod.rs` | Three variants **appended to the tail** of `enum Operation` (after `DeleteDockerRegistryAccount`): `DeleteRegistryArtifact`, `RetagRegistryArtifact`, `RefreshRegistryCache` | 3 | **HIGH** — append-only to minimise conflict |
| 4 | `bin/core/src/api/execute/deployment.rs` | `crate::registry::gate::check_deploy(...)` — inserted after image resolution, before dispatch (~line 188) | 1 | LOW |
| 5 | `bin/core/src/api/execute/stack.rs` | Same gate call — after `setup_stack_execution` (~line 114), before periphery dispatch (~line 214) | 1 | LOW |
| 6 | `ui/src/router.tsx` | One `lazy()` import + `<Route path="registry/*">` — **must be placed before the `:type` catch-all at line 80** | 2 | LOW |
| 7 | `ui/src/app/sidebar.tsx` | One `<SidebarLink label="Registry" to="/registry">` block (reuses existing `ICONS.Image`) | ~6 | LOW |

### Deliberately NOT touched (verified alternatives exist)

| File | Why avoided | Alternative used |
|---|---|---|
| `lib/database/src/lib.rs` | Would add a collection field | `pub db: Database` at `lib/database/src/lib.rs:72` → `db_client().db.collection::<T>("...")` |
| `client/core/rs/src/entities/provider.rs` | Would force a `types.ts` regen | Own `registry_config` collection; credentials read-only via `registry_token()` (`bin/core/src/helpers/mod.rs:158-183`) |
| `bin/core/src/api/{read,write,execute}/mod.rs` | Would add enum variants + a `types.ts` diff | Own `/registry` axum router + hand-written TS types |
| `bin/core/src/api/listener/**` | Would need a third webhook auth type | Own `/registry/events` endpoint with `ce-type`/`ce-source` validation |
| `client/core/rs/src/entities/alert.rs` + 5 alerter files | Adding an `AlertData` variant breaks 5 exhaustive `match` blocks | Existing `AlertData::Custom { message, details }` (`alert.rs:351`), messages prefixed `[Registry CVE]` |
| `bin/core/src/helpers/update.rs` | `init_execution_match!` dispatch | Handlers call `make_update` / `add_update` directly with `ResourceTarget::system()` (`entities/mod.rs:1491`) |
| `ui/src/lib/socket.tsx` | Operation-keyed cache invalidation | `refetchInterval: 10_000` polling (the existing `resources/server/docker/images.tsx:23` pattern) + manual invalidation after mutations |
| `bin/core/src/resource/refresh.rs` | Would add a sweep call | Self-scheduled `tokio::spawn` interval loop inside `registry/cache/reconcile.rs` |

---

## New files owned by this track (zero conflict surface)

```
bin/core/src/registry/
├── mod.rs                  # router(): /events (unauthed) + authed API router; admin guard
├── config.rs               # registry_config collection; creds via registry_token()
├── zot/{mod,client,graphql,types,rest}.rs
├── cache/{mod,model,reconcile}.rs
├── events/{mod,auth,dispatch}.rs
├── gate.rs                 # check_deploy() — the 2 upstream call sites
└── api/{repos,artifacts,cve,config}.rs

ui/src/lib/registry/{client,types,hooks}.ts
ui/src/pages/registry/{index,repos,repo,artifact,security,cve-diff,settings}.tsx
ui/src/components/registry/{link,severity-badge}.tsx

example/zot/config.json
scripts/registry-prototype.ts
```

---

## Known gotchas encoded in this design

- **zot events are fire-and-forget** — no retry, no queue (`pkg/extensions/events/extension.go`).
  The reconciliation sweep is authoritative; events are only the fast path.
- **zot GC and retention deletions emit NO events.** `ImageDeleted` has exactly one call site,
  the HTTP DELETE handler (`pkg/storage/imagestore/imagestore.go:882`); `pkg/storage/gc/gc.go`
  bypasses the recorder entirely. Without the sweep, the cache silently drifts.
- **GraphQL `Size` fields are `String`**, not numbers (int64 safety). Parse to `u64`/`i64`.
- **`/registry/events` must sit OUTSIDE the auth layer** — zot sends its own bearer token, not
  a Komodo JWT.
- **The deploy gate fails open** for images not tracked in a configured registry.

---

## Sync procedure

```bash
git checkout upstream-main && git pull          # refresh pristine mirror from moghtech
git checkout feat/registry
git merge v2.4.0                                # merge a TAG, not the moving tip
# expect conflicts only in the 7 files above
run gen-client                                  # diff vs upstream should be ONLY the 3 Operation variants
cargo build -p komodo_core
cd ui && yarn tsc --noEmit && yarn build
```

`client/core/ts/src/types.ts` is generated and committed upstream. Conflicts in it are
self-healing — never hand-merge:

```bash
git checkout --theirs -- client/core/ts/src/types.ts && run gen-client
```

---

## Branch topology

| Branch | Tracks | Checkout | Role |
|---|---|---|---|
| `main` | `origin/main` | `~/Projects/komodo` | Final destination |
| `feat/registry` | `origin/feat/registry` | — | **This track** |
| `feat/ui-theme` | `origin/feat/ui-theme` | `~/Projects/komodo-ui` (worktree) | UI + theme track |
| `upstream-main` | `upstream/main` | — | Pristine moghtech mirror |

`upstream` remote has its push URL set to `DISABLED_read_only_remote` — accidental pushes to
the original repository fail immediately.
