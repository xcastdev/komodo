# STATE — UI + Theme Modernization

| Field | Value |
|---|---|
| **Slug** | `ui-theme-modernization` |
| **Lifecycle** | `planned` |
| **Branch** | `feat/ui-theme` |
| **Worktree** | `~/Projects/komodo-ui` |
| **Base** | upstream `v2.3.0` (`97efa4808`) |
| **Ledger** | `docs/fork/ui-theme.md` |
| **Sibling track** | `zot-registry-bolton` on `feat/registry` (independent) |
| **Current phase** | none started |
| **Upstream conflict budget** | 3-4 files / ~6 lines |
| **v1 depth** | theme-level (tokens + shared components); **not** per-page redesign |

## Phase status

| Phase | Name | Status |
|---|---|---|
| 0 | Spikes (alias round-trip, theme.scss) | not started |
| 1 | Alias wiring + custom ThemeProvider | not started |
| 2 | theme.scss shim | not started |
| 3 | Shadow shared components (rank 1-7) | not started |
| 4 | Visual sweep + merge drill | not started |

## Blocking gates

| Gate | Blocks | Status |
|---|---|---|
| S1 alias round-trip resolves, subpath SCSS intact | Phase 1 | unverified |
| S2 `theme.scss` enumerated + shimmable verdict | Phase 2, **and sets its S/M estimate** | unverified |

## Component shadowing progress

| Rank | Export(s) | Status |
|---|---|---|
| 1 | `Section` | not started |
| 2 | `Page` | not started |
| 3 | `DataTable`, `SortableHeader` | not started |
| 4 | `EntityHeader`, `EntityPage` | not started |
| 5 | `Config`, `ConfigItem`, `ConfigInput`, `ConfigList`, `ConfigSwitch` | not started |
| 6 | `StatusBadge` | not started |
| 7 | `MobileFriendlyTabs`, `MobileFriendlyTabsSelector`, `TabNoContent` | not started |
| 8+ | `ConfirmButton`, `SearchInput`, `CopyButton`, `InfoCard`, `FancyCard`, `StatBar`, `StatCell` | optional |

## Facts to record during implementation

| Item | Value |
|---|---|
| `mogh_ui` version pinned | — |
| `theme.scss` line count | — |
| `theme.scss` variables exported | — |
| Shimmable verdict | — |
| Components reading SCSS tokens directly | — |
| Final upstream file/line count | — |

## Decision log

| Date | Decision |
|---|---|
| — | Intercept `mogh_ui` via Vite/tsconfig alias; **`sed` across 241 files rejected** (would put fork diff on every import line upstream touches) |
| — | Exact-match regex `/^mogh_ui$/` required so `mogh_ui/index.scss` + `mogh_ui/theme.scss` keep resolving |
| — | v1 scope is theme-level, not per-page redesign; shim enables later escalation |
| — | `mogh_ui` auth exports (`useAuthState`, `LoginPage`, …) re-exported untouched — replacing them breaks login |
| — | `hexColorByIntention` signature preserved (~30 consumers); only its output is re-themed |
| — | `mogh_ui` pinned to an exact version — private, source-shipped, unversioned internals |
| — | Registry UI work split to `feat/registry`; this track touches no Rust and no registry files |
