# STATE — zot Registry Bolt-on

| Field | Value |
|---|---|
| **Slug** | `zot-registry-bolton` |
| **Lifecycle** | `planned` |
| **Branch** | `feat/registry` |
| **Base** | upstream `v2.3.0` (`97efa4808`) |
| **Ledger** | `docs/fork/registry.md` |
| **Sibling track** | `ui-theme-modernization` on `feat/ui-theme` (independent) |
| **Current phase** | none started |
| **Upstream conflict budget** | 7 files / ~15 lines |

## Phase status

| Phase | Name | Status |
|---|---|---|
| 0 | zot deployment + migration | not started |
| 1 | Spikes + TS prototype | not started |
| 2 | Backend module | not started |
| 3 | Registry UI | not started |
| 4 | Gate, alerts, linkage | not started |
| 5 | Hardening + merge drill | not started |

## Blocking gates

| Gate | Blocks | Status |
|---|---|---|
| S1 `db.collection()` compiles outside `lib/database` | Phase 2 | unverified |
| S2 `authenticate_request` in a custom router | Phase 2 | unverified |
| S3 `registry/*` outranks `:type` catch-all | Phase 3 | unverified |
| S4 `ExpandedRepoInfo` full-tag hydration | Phase 2 query design | unverified |

## Measurements to record during implementation

| Metric | Value |
|---|---|
| zot RSS idle | — |
| zot RSS under Trivy scan | — |
| `ExpandedRepoInfo` latency per repo | — |
| Chosen sweep interval | — |
| Chosen CVE block threshold | — |

## Decision log

| Date | Decision |
|---|---|
| — | Bolt-on architecture: own router + collections + hand-written TS types; bypass typeshare except 3 `Operation` variants |
| — | zot API keys for identity; `auth.bearer` rejected (disables htpasswd/LDAP/OpenID/apikey/session/mTLS/anonymous) |
| — | Reconciliation sweep authoritative; zot GC/retention emit no events |
| — | `AlertData::Custom` reused instead of a new variant (would break 5 exhaustive matches) |
| — | Registry is not a `KomodoResource`; Komodo permissions untouched |
| — | UI/theme work split to `feat/ui-theme`; this track does registry-only UI |
