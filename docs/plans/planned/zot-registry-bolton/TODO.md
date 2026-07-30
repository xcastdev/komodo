# TODO — zot Registry Bolt-on

Branch `feat/registry` · Ledger `docs/fork/registry.md` · Plan `PLAN.md`

---

## Phase 0 — zot deployment + migration

- [ ] Deploy zot **full** image (not `zot-minimal`) as a Komodo Stack
- [ ] Config: `http.compat: ["docker2s2"]` (without it `docker push` fails outright)
- [ ] Config: `http.auth.htpasswd` + `apikey: true` — **never** `auth.bearer`
- [ ] Config: `storage.retention` with catch-all `{"patterns": [".*"]}` **last**
- [ ] Config: `storage.gc: true`, `gcDelay: "24h"` (protects staged multi-arch manifests)
- [ ] Config: `log.audit` enabled (only place GC deletions surface)
- [ ] Config: `storage.maxRepos` quota
- [ ] Config: `extensions.events` HTTP sink → `/registry/events` with a shared secret
- [ ] Config: `extensions.search` (Trivy CVE scanning) + `ui`
- [ ] Commit reference config to `example/zot/config.json`
- [ ] Add temporary `sync` block: `urls: [registry:3]`, `content: [{prefix:"**"}]`, `preserveDigest: true`
- [ ] Verify ≥3 image digests match between registry:3 and zot
- [ ] Set registry:3 read-only; retire after verification; remove the sync block
- [ ] Create htpasswd entries (self + `komodo`)
- [ ] Create zot API keys via `POST /zot/auth/apikey`
- [ ] Store the komodo key as an `ImageRegistryAccount` in Komodo settings
- [ ] Confirm a Build pushes and a Deployment pulls through periphery unchanged

## Phase 1 — spikes + prototype (gates Phase 2)

- [ ] **S1** — scratch module: `db_client().db.collection::<T>("x")` compiles
- [ ] **S2** — port `user_router()` into a `/registry` router; authed curl → 200, unauthed → 401
- [ ] **S3** — add `registry/*` route before `:type` (`ui/src/router.tsx:80`); confirm it wins
- [ ] **S4** — TS Action prototype:
  - [ ] read zot creds via `komodo.read("GetImageRegistryAccount", …)`
  - [ ] `GET /v2/_oci/ext/discover` → confirm `search` present
  - [ ] `/v2/_catalog` → per-repo `ExpandedRepoInfo` fan-out (concurrency ≈ 4)
  - [ ] `CVEListForImage` on one known-vulnerable image
  - [ ] store result in a Variable; confirm all tags hydrated
  - [ ] record zot RSS under scanning in `docs/fork/registry.md`
  - [ ] archive script to `scripts/registry-prototype.ts`; delete the Action

## Phase 2 — backend module

- [ ] Append 3 `Operation` variants to the enum tail in `client/core/rs/src/entities/mod.rs`
- [ ] `run gen-client` — confirm diff is **only** those 3 variants
- [ ] `registry/config.rs` — `registry_config` collection + CRUD
- [ ] `registry/zot/client.rs` + `rest.rs` — REST, auth via `registry_token()`, discover probe
- [ ] `registry/zot/graphql.rs` + `types.rs` — ⚠️ parse `Size` from `String` to `u64`
- [ ] `registry/cache/{model,mod}.rs` — `registry_artifacts` collection
- [ ] `registry/cache/reconcile.rs` — sweep + self-scheduled `tokio` interval loop
- [ ] `registry/events/{mod,auth,dispatch}.rs` — `ce-type` dispatch, bearer validation
- [ ] `registry/api/{repos,artifacts,cve,config}.rs` — handlers with `user.admin` guard
- [ ] Handlers call `make_update`/`add_update` with `ResourceTarget::system()`
- [ ] `registry/mod.rs` — `router()`: unauthed `/events` merged with authed API router
- [ ] Wire `mod registry;` in `bin/core/src/main.rs`
- [ ] Wire `.nest("/registry", …)` in `bin/core/src/api/mod.rs`
- [ ] Verify: authed 200 / unauthed 401 / forged-bearer event 401
- [ ] Verify: push → cache row ≤5 s
- [ ] Verify: disable sink, delete tag in zot → sweep heals cache
- [ ] Verify: delete-tag appears in Updates feed

## Phase 3 — registry UI (registry-only, no theme work)

- [ ] `ui/src/lib/registry/client.ts` — auth header per `client/core/ts/src/lib.ts:73-80`
- [ ] `ui/src/lib/registry/types.ts` — hand-written type mirrors
- [ ] `ui/src/lib/registry/hooks.ts` — react-query, `refetchInterval: 10_000`
- [ ] `ui/src/pages/registry/index.tsx` — internal `<Routes>`
- [ ] `repos.tsx` · `repo.tsx` — table pattern from `resources/server/docker/images.tsx`
- [ ] `artifact.tsx` — pattern from `pages/docker/image.tsx`
- [ ] `security.tsx` · `cve-diff.tsx` — pattern from `pages/alerts.tsx`
- [ ] `settings.tsx` — pattern from `pages/settings/providers/index.tsx`
- [ ] `components/registry/{link,severity-badge}.tsx`
- [ ] Add lazy import + route to `ui/src/router.tsx` (**before** `:type`)
- [ ] Add `<SidebarLink>` to `ui/src/app/sidebar.tsx`
- [ ] `yarn tsc --noEmit && yarn build` clean
- [ ] Verify CVE counts match `CVEListForImage.Summary`
- [ ] Verify delete removes tag in zot and row disappears ≤10 s

## Phase 4 — gate, alerts, linkage

- [ ] `registry/gate.rs` — `check_deploy()`; fail-open for untracked registries
- [ ] Add threshold + `cve_allowlist` to `registry_config`
- [ ] Insert gate call in `bin/core/src/api/execute/deployment.rs` (~line 188)
- [ ] Insert gate call in `bin/core/src/api/execute/stack.rs` (after `setup_stack_execution`)
- [ ] Verify: CRITICAL image blocked with CVE ID + threshold in the message
- [ ] Verify: allowlisting that CVE permits the deploy
- [ ] Verify: untracked-registry image deploys (fail-open)
- [ ] Verify: both hold for Stack deploys too
- [ ] CVE alerts via `AlertData::Custom`, message prefixed `[Registry CVE]`
- [ ] Verify alert delivery to a test Alerter
- [ ] Linkage endpoint — join cache digests against deployment/stack running digests
- [ ] Linkage section on `artifact.tsx`; verify against `ListDeployments`

## Phase 5 — hardening

- [ ] Reconcile `docs/fork/registry.md` against actual `git diff --name-only main...feat/registry`
- [ ] Record measured zot RAM + chosen thresholds in the ledger
- [ ] Merge drill: `git merge <upstream-tag>` → conflicts only in ledger files
- [ ] `run gen-client` clean after merge
- [ ] `cargo build -p komodo_core` + `yarn build` green after merge
