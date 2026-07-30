# Plan: zot Registry Bolt-on

**Slug:** `zot-registry-bolton`
**Branch:** `feat/registry` → `main`
**Ledger:** `docs/fork/registry.md`
**Sibling track:** `ui-theme-modernization` on `feat/ui-theme` (independent; no coordination required)

---

## 1. Goal and success criteria

Add zot-backed container-registry management to the Komodo fork as a self-contained bolt-on
module, fully replacing the need to run CNCF Harbor, while keeping this track's upstream-merge
conflict surface at **7 files / ~15 lines**.

**Done when all of the following hold:**

| # | Criterion |
|---|---|
| 1 | `docker push` and `docker pull` succeed against zot using a `zak_` API key, from both a periphery host and a laptop; Harbor is never deployed |
| 2 | Registry pages list repos, tags, and CVE data; the cache survives zot GC/retention deletions (which emit no events) via the reconciliation sweep |
| 3 | A deploy of an image exceeding the configured CVE severity threshold is **blocked** with a message naming the CVE and threshold; allowlisting that CVE permits the deploy; an image from an untracked registry deploys unimpeded (fail-open) |
| 4 | An artifact page lists which deployments/stacks currently run that digest |
| 5 | Registry delete/retag operations appear in Komodo's Updates feed |
| 6 | `git merge <upstream-tag>` produces conflicts only in the 7 files listed in `docs/fork/registry.md`, and `run gen-client` yields a diff containing **only** the 3 new `Operation` variants |

---

## 2. Scope boundaries

### In scope

- zot deployment configuration + migration off `registry:3`
- Throwaway TypeScript Action prototype to validate GraphQL/reconciliation before writing Rust
- `bin/core/src/registry/**` — zot REST + GraphQL client, own Mongo collections, own axum
  router, CloudEvents ingest endpoint, reconciliation sweep, deploy gate
- `ui/src/pages/registry/**`, `ui/src/lib/registry/**`, `ui/src/components/registry/**` —
  **registry pages only**
- Vulnerable-deploy gate, CVE allowlist, CVE alerts, build→artifact→deployment linkage
- 3 append-only `Operation` enum variants for Updates-feed audit trail

### Out of scope

| Excluded | Rationale |
|---|---|
| Theme system, `mogh_ui` aliasing, `ThemeProvider`, shared-component restyling | Owned by `feat/ui-theme` |
| `ui/vite.config.ts`, `ui/tsconfig.json`, `ui/src/main.tsx` | Owned by `feat/ui-theme` |
| Bearer token issuer for zot | Verified: enabling `auth.bearer` disables htpasswd, LDAP, OpenID, API keys, session auth (breaks zui login), mTLS, and anonymous policies — with no config cross-validation to warn you (`pkg/api/authn.go:59-67`) |
| Harbor projects / namespaces / members / roles | Multi-tenancy explicitly not wanted; zot `accessControl` globs cover path-scoped policy |
| Changes to Komodo's permission system | Sole admin; `get_check_permissions()` already short-circuits on `user.admin` (`bin/core/src/permission.rs:50`) |
| Registry as a `KomodoResource` | Avoids ~50 registration edits across ~20 files |
| Reject-unsigned-on-**push** | Impossible in zot: `VerifySignature` runs only in a background scheduler task, never in the push handler |
| Per-tag-pattern immutability, P2P preheat, tracing, pull-count log parsing, quotas beyond `maxRepos` | Low value for a solo operator, or unsupported |

---

## 3. Assumptions and open questions

**Assumptions**

- Solo operator; no additional Komodo users will be created
- zot ≥ v2.1.18, **full** image (`events` and `search` are Go build-tag gated; `zot-minimal` lacks them)
- Fork base is upstream `v2.3.0` (`97efa4808`)
- The UI fetch wrapper mirrors the verified client auth header pattern: `authorization: <jwt>` or
  `x-api-key` (`client/core/ts/src/lib.ts:73-80`)

**Open questions** — all mechanical, resolved by Phase 1 spikes. None are blocking.

| # | Question | Resolved by |
|---|---|---|
| 1 | Does `db_client().db.collection::<T>()` compile from outside `lib/database`? | Spike S1 |
| 2 | Does `authenticate_request` work in a custom router? | Spike S2 |
| 3 | Does `registry/*` outrank the `:type` catch-all (`ui/src/router.tsx:80`)? | Spike S3 |
| 4 | Does `ExpandedRepoInfo` return every tag fully hydrated? | Prototype S4 |
| 5 | zot RSS under Trivy CVE scanning (no sizing docs exist) | Prototype S4 |

---

## 4. Proposed design

**Bolt-on, not interleaved.** All logic lives in new directories. Upstream files receive only
one-line additive insertions at registration points.

### Key decisions

| Decision | Rationale |
|---|---|
| **Own axum router** nested at `/registry`, not `ReadRequest`/`WriteRequest` variants | Keeps `client/core/ts/src/types.ts` byte-identical to upstream, so `run gen-client` never conflicts. Template: `user_router()` at `bin/core/src/api/mod.rs:48-57` gives `Extension<User>` via `authenticate_request::<KomodoAuthImpl, false>` |
| **Own Mongo collections** via the public `db` handle | `pub db: Database` at `lib/database/src/lib.rs:72` → `db_client().db.collection::<T>("registry_artifacts")`. Zero DB-crate edits |
| **Hand-written TS types** + own react-query hooks | Deliberate, documented divergence for one subsystem. Polling (`refetchInterval: 10_000`) replaces Operation-keyed websocket invalidation, so `ui/src/lib/socket.tsx` is untouched |
| **`/registry/events` outside the auth layer** | zot sends its own bearer token, not a Komodo JWT. Split router: unauthenticated `/events` sub-router merged with an authed API router |
| **Admin guard in handlers** | `authenticate_request` authenticates but does not authorize; handlers check `user.admin` |
| **Reconciliation sweep is authoritative** | zot GC/retention deletions emit **no** events — verified: `ImageDeleted` has one call site (`pkg/storage/imagestore/imagestore.go:882`, the HTTP DELETE handler); `pkg/storage/gc/gc.go` bypasses the recorder. Events are the fast path only |
| **Self-scheduled sweep** (`tokio::spawn` inside the module) | Avoids editing `bin/core/src/resource/refresh.rs` |
| **`AlertData::Custom`** for CVE alerts | Verified to exist at `client/core/rs/src/entities/alert.rs:351` — `Custom { message, details }`. Adding a new variant would break 5 exhaustive `match` blocks (`alert/mod.rs`, `slack.rs`, `discord.rs`, `ntfy.rs`, `pushover.rs`). Messages prefixed `[Registry CVE]` for filterability |
| **Direct `make_update`/`add_update`** with `ResourceTarget::system()` | Avoids the `init_execution_match!` macro in `bin/core/src/helpers/update.rs`. `ResourceTarget::system()` verified at `client/core/rs/src/entities/mod.rs:1491` |
| **Config in own `registry_config` collection**, credentials read-only via `registry_token()` | Avoids editing `provider.rs` (which would force a `types.ts` regen). `registry_token()` at `bin/core/src/helpers/mod.rs:158-183` already resolves DB-then-config |
| **zot API keys for identity**, never `auth.bearer` | Per-user, expiring, repo-scoped, revocable, SHA-256 at rest, works as the `docker login` password |

### Module layout

```
bin/core/src/registry/
├── mod.rs                  # router(): /events (unauthed) merged with authed API router + admin guard
├── config.rs               # registry_config collection; creds via registry_token()
├── zot/
│   ├── mod.rs
│   ├── client.rs           # reqwest; Basic auth; /v2/_oci/ext/discover capability probe
│   ├── graphql.rs          # ExpandedRepoInfo, CVEListForImage, CVEDiffListForImages, GlobalSearch
│   ├── types.rs            # ⚠️ Size fields are GraphQL String → parse to u64
│   └── rest.rs             # /v2/_catalog, DELETE manifests, multi-tag PUT ?tag=a&tag=b
├── cache/
│   ├── mod.rs              # registry_artifacts collection
│   ├── model.rs            # { repo, tag, digest, size, pushed_at, last_pull, download_count,
│   │                       #   media_type, platforms, is_signed, scan_summary }
│   └── reconcile.rs        # sweep + self-scheduled tokio interval loop
├── events/
│   ├── mod.rs              # POST /registry/events
│   ├── auth.rs             # bearer vs registry_config.event_secret
│   └── dispatch.rs         # ce-type switch → cache write | auto-deploy | alert
├── gate.rs                 # check_deploy() — the 2 upstream call sites
└── api/
    ├── repos.rs            # GET /registry/repos, /repos/:repo
    ├── artifacts.rs        # GET/DELETE artifact, POST retag, GET linkage
    ├── cve.rs              # GET /registry/cve/*, /cve/diff
    └── config.rs           # GET/PUT /registry/config
```

### Event dispatch contract

zot sends CloudEvents **binary mode** — attributes as `ce-*` HTTP headers, JSON body.

| `ce-type` | Action |
|---|---|
| `zotregistry.image.updated` | Upsert cache row; evaluate auto-deploy |
| `zotregistry.image.deleted` | Remove cache row |
| `zotregistry.image.scanned` | Attach `ImageScanSummary`; alert if severity worsened |
| `zotregistry.repository.created` | Seed repo |
| `zotregistry.image.lint_failed` | Optional alert |

---

## 5. File-by-file change plan

### Modified upstream — the entire conflict surface (7 files, ~15 lines)

| File | Change | Lines |
|---|---|---|
| `bin/core/src/main.rs` | `mod registry;` inserted alphabetically among existing `mod` decls (after `mod resource;`, ~line 23) | 1 |
| `bin/core/src/api/mod.rs` | `.nest("/registry", crate::registry::router())` in the `app()` nest chain (~line 37) | 1 |
| `client/core/rs/src/entities/mod.rs` | Append to `enum Operation` tail (after `DeleteDockerRegistryAccount`): `DeleteRegistryArtifact`, `RetagRegistryArtifact`, `RefreshRegistryCache` | 3 |
| `bin/core/src/api/execute/deployment.rs` | `crate::registry::gate::check_deploy(...).await?;` after image resolution, before dispatch (~line 188) | 1 |
| `bin/core/src/api/execute/stack.rs` | Same call after `setup_stack_execution` (~line 114), before periphery dispatch (~line 214) | 1 |
| `ui/src/router.tsx` | One `lazy()` import + `<Route path="registry/*" element={<Registry />} />` — **placed before the `:type` catch-all at line 80** | 2 |
| `ui/src/app/sidebar.tsx` | One `<SidebarLink label="Registry" to="/registry">` block, reusing existing `ICONS.Image` | ~6 |

### Created — backend

All files under `bin/core/src/registry/` per the module layout in §4.

### Created — frontend (registry-only)

| File | Donor pattern |
|---|---|
| `ui/src/lib/registry/client.ts` | fetch wrapper; auth header mirroring `client/core/ts/src/lib.ts:73-80` |
| `ui/src/lib/registry/types.ts` | hand-written mirrors of the Rust API types |
| `ui/src/lib/registry/hooks.ts` | react-query wrappers; `refetchInterval: 10_000` |
| `ui/src/pages/registry/index.tsx` | internal `<Routes>` — the single upstream route target |
| `ui/src/pages/registry/repos.tsx` | `ui/src/resources/server/docker/images.tsx` (DataTable + `filterBySplit` + SearchInput) |
| `ui/src/pages/registry/repo.tsx` | same table pattern |
| `ui/src/pages/registry/artifact.tsx` | `ui/src/pages/docker/image.tsx` (`PageGuard` → `ResourceSubPage` → `Section` + `DataTable`) |
| `ui/src/pages/registry/security.tsx` | `ui/src/pages/alerts.tsx` (`Page` + URL-param filters + `keepPreviousData`) |
| `ui/src/pages/registry/cve-diff.tsx` | same |
| `ui/src/pages/registry/settings.tsx` | `ui/src/pages/settings/providers/index.tsx` (`SharedTextUpdate` inline edit) |
| `ui/src/components/registry/link.tsx` | `ui/src/components/docker/link.tsx` |
| `ui/src/components/registry/severity-badge.tsx` | `StatusBadge` + `hexColorByIntention` |

> Registry pages import from `mogh_ui` like every existing page. When `feat/ui-theme` aliases
> `mogh_ui`, these are re-skinned automatically with no edits here.

### Created — other

| File | Purpose |
|---|---|
| `example/zot/config.json` | Reference zot configuration from Phase 0 |
| `scripts/registry-prototype.ts` | Archived Phase 1 Action script |
| `docs/fork/registry.md` | ✅ already committed (`c2c5484f8`) |

---

## 6. Dependency-ordered phases

| Phase | Deliverable | Depends on | Effort |
|---|---|---|---|
| **0** | zot deployed; migrated off `registry:3`; API keys issued | — | ~2 days |
| **1** | 3 spikes + TS Action prototype (gates all Rust work) | 0 | ~2 days |
| **2** | Backend module: Operation variants, config, zot client, cache, events, reconcile, API | 1 | 1-2 wk |
| **3** | Registry UI pages | 2 | 2-3 wk |
| **4** | Deploy gate, CVE allowlist, CVE alerts, build↔artifact↔deployment linkage | 2 (UI section needs 3) | ~2 wk |
| **5** | Hardening + upstream merge drill | 2-4 | 2-3 days |

---

## 7. Acceptance criteria per phase

### Phase 0 — zot deployment

| Check | Pass threshold | Command |
|---|---|---|
| Registry reachable, `search` enabled | `extensions` array contains `/v2/_zot/ext/search` | `curl -s localhost:5000/v2/_oci/ext/discover \| jq` |
| API-key auth works | exit 0 | `docker login <host> -u komodo -p zak_...` |
| Push/pull round-trip | exit 0 both | `docker push <host>/test:1 && docker pull <host>/test:1` |
| Migration fidelity | digests identical between registry:3 and zot for ≥3 sample images | `docker buildx imagetools inspect --raw` both sides, `sha256sum` compare |
| Events sink wired | zot log shows a POST attempt to `/registry/events` after a push | `docker logs zot 2>&1 \| grep -i event` |

### Phase 1 — spikes

| # | Check | Pass threshold |
|---|---|---|
| S1 | `db_client().db.collection::<T>("x")` compiles in a scratch module | `cargo build -p komodo_core` exit 0 |
| S2 | Custom router with `authenticate_request` layer | authed `curl` → 200; no-token `curl` → 401 |
| S3 | Route precedence | `/registry` renders the test component, **not** the `:type` resource page |
| S4 | Prototype output | Variable contains ≥1 repo with all tags, digests, sizes, and a scan summary; zot RSS recorded in `docs/fork/registry.md` |

**Gate:** S1 and S2 must pass before Phase 2 begins. S3 must pass before Phase 3.

### Phase 2 — backend

| Check | Pass threshold | Command |
|---|---|---|
| Builds | exit 0 | `cargo build -p komodo_core` |
| **typeshare surface unchanged except variants** | diff shows exactly 3 added lines, all `Operation` variants | `run gen-client && git diff --stat client/core/ts/` |
| Authed API responds | HTTP 200, JSON array | `curl -s -o /dev/null -w '%{http_code}' localhost:9120/registry/repos -H "authorization: $JWT"` |
| Unauthed API rejected | HTTP 401 | same without header |
| Event auth rejects forged bearer | HTTP 401 | `curl -X POST .../registry/events -H "authorization: Bearer wrong"` |
| Event ingest works | cache row appears ≤5 s after a `docker push` | query `registry_artifacts` in Mongo |
| **Sweep heals dropped events** | after disabling the events sink and deleting a tag directly in zot, the cache row disappears within one sweep interval | disable sink → `curl -X DELETE /v2/<repo>/manifests/<digest>` → wait → query Mongo |
| Audit trail | delete-tag produces an Updates-feed entry with operation `DeleteRegistryArtifact` | `curl .../read -d '{"type":"ListUpdates","params":{}}'` |

### Phase 3 — registry UI

| Check | Pass threshold | Command |
|---|---|---|
| Types + build | exit 0 both | `cd ui && yarn tsc --noEmit && yarn build` |
| Navigation | repos → repo → artifact reachable by click, no console errors | manual |
| CVE accuracy | severity counts on the artifact page equal `CVEListForImage.Summary` for a known-vulnerable image (e.g. `alpine:3.10`) | compare UI vs `curl` GraphQL |
| Delete round-trip | tag removed in zot **and** row disappears from UI within 10 s (poll interval) | manual + `curl /v2/<repo>/tags/list` |
| No theme drift | registry pages render with stock `mogh_ui` styling (this track adds no theme code) | manual |

### Phase 4 — gate, alerts, linkage

| Check | Pass threshold |
|---|---|
| Gate blocks | deploy of an image with a CRITICAL CVE fails; error text names the CVE ID and the configured threshold |
| Allowlist releases | after adding that CVE ID to the allowlist, the same deploy succeeds |
| Fail-open | an image from a registry not present in `registry_config` deploys successfully |
| Stack parity | both criteria above hold for a Stack deploy as well as a Deployment |
| Linkage | artifact page lists exactly the deployments whose running digest matches; verified against `ListDeployments` |
| Alert fires | a worsened scan produces an Alert whose `message` starts with `[Registry CVE]`, delivered to a test Alerter |

### Phase 5 — hardening

| Check | Pass threshold |
|---|---|
| Ledger accurate | every file in `git diff --name-only main...feat/registry` that is not newly created appears in `docs/fork/registry.md` |
| Merge drill | `git merge <tag>` conflicts confined to ledger files; `run gen-client` clean; `cargo build` + `yarn build` exit 0 |

---

## 8. Validation and verification

```bash
# build
cargo build -p komodo_core && cargo build -p komodo_periphery

# generated-client drift (the primary regression signal for this design)
run gen-client && git diff --stat client/core/ts/          # expect: Operation variants only

# frontend
cd ui && yarn tsc --noEmit && yarn build

# API smoke
curl -s localhost:9120/registry/repos -H "authorization: $JWT" | jq length
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:9120/registry/events \
  -H "authorization: Bearer wrong"                          # expect 401

# ledger accuracy
git diff --name-only main...feat/registry | grep -v '^docs/\|^bin/core/src/registry/\|^ui/src/\(pages\|lib\|components\)/registry/\|^example/\|^scripts/'
# every line printed MUST appear in docs/fork/registry.md

# merge drill
git checkout upstream-main && git pull
git checkout feat/registry && git merge v2.4.0
run gen-client && run gen-resource-schema
cargo build -p komodo_core && (cd ui && yarn build)
```

If `client/core/ts/src/types.ts` conflicts, never hand-merge:

```bash
git checkout --theirs -- client/core/ts/src/types.ts && run gen-client
```

---

## 9. Risks, regressions, rollback

| Risk | Likelihood | Mitigation | Rollback |
|---|---|---|---|
| `registry/*` swallowed by the `:type` catch-all | Low | Spike S3 gates Phase 3 | Use a distinct prefix (`/reg`) — 1-line change |
| zot events silently dropped (no retry by design) | **Certain over time** | Sweep is authoritative; explicitly tested in Phase 2 | n/a — architectural, not a defect |
| GC/retention deletes tags with no event | **Certain** | Same sweep; `log.audit` enabled in Phase 0 as a cross-check | n/a |
| Deploy gate blocks a needed deploy at a bad moment | Medium | Fail-open for untracked images; per-registry threshold | Set threshold to `None` in registry settings — takes effect immediately, no rebuild |
| Upstream reshapes `api/mod.rs` nest chain or execute handlers | Medium | Only 7 lines total, all in the ledger | Re-insert the call site; the module itself is unaffected |
| `Operation` enum conflicts (`entities/mod.rs` is HIGH churn) | Medium | Append-only at the tail | Conflict resolves as "both sides appended" |
| Multi-arch staged manifests deleted by zot GC before tagging | Low | `gcDelay: 24h` set in Phase 0 | Raise `gcDelay` |
| zot RAM under Trivy exceeds host budget | Unknown | Measured in Phase 1 (S4) before sizing | Disable the `search` CVE sub-feature; lose scanning, keep browsing |

**Full rollback:** remove the 2 wiring lines (`main.rs`, `api/mod.rs`) and delete
`bin/core/src/registry/`. Orphaned Mongo collections (`registry_artifacts`, `registry_config`)
are inert — no migration needed. Remove the 2 gate call sites to restore unconditional deploys.
Each phase is independently revertible.

---

## 10. Notes

- Because this module is self-contained, it is **proposable upstream**. If moghtech ever wants
  registry browsing, divergence could drop to zero — the best possible end state for a fork.
  A sprawling interleaved implementation would not be proposable.
- The one deliberate architectural divergence from Komodo convention (bypassing typeshare for
  this subsystem) is documented in `docs/fork/registry.md` so a future reader understands it was
  a choice, not an oversight.
