# Plan: UI + Theme Modernization

**Slug:** `ui-theme-modernization`
**Branch:** `feat/ui-theme` → `main`
**Worktree:** `~/Projects/komodo-ui`
**Ledger:** `docs/fork/ui-theme.md`
**Sibling track:** `zot-registry-bolton` on `feat/registry` (independent; no coordination required)

---

## 1. Goal and success criteria

Give the Komodo fork its own visual identity — custom theme tokens plus re-skinned shared
components — applied across every existing page, **without modifying the 241 files that import
`mogh_ui`**, and keeping this track's upstream-merge conflict surface at **3-4 files / ~6 lines**.

**Done when all of the following hold:**

| # | Criterion |
|---|---|
| 1 | `yarn tsc --noEmit && yarn build` exit 0 with the alias interception active |
| 2 | Every existing page renders with fork theme tokens — verified by a manual sweep of dashboard, a resource page of each type, settings (all tabs), updates, alerts, stats, terminals, login |
| 3 | `Section`, `Page`, `DataTable`, `EntityHeader`/`EntityPage`, `Config*`, `StatusBadge`, and tabs are visibly restyled versus stock Komodo (side-by-side screenshot comparison) |
| 4 | Login and auth flows work unchanged — `mogh_ui` auth exports re-exported untouched |
| 5 | Both light and dark modes render correctly; `ThemeToggle` still switches them |
| 6 | `git merge <upstream-tag>` produces conflicts only in the files listed in `docs/fork/ui-theme.md` |
| 7 | Zero Rust files changed on this branch: `git diff --name-only main...feat/ui-theme -- '*.rs'` is empty |

**Explicit non-goal for v1:** per-page layout redesign. This is theme-level — tokens plus shared
components. The shim makes escalating to per-page work possible later, incrementally.

---

## 2. Scope boundaries

### In scope

- Vite/tsconfig alias interception of `mogh_ui`
- Local shim module re-exporting all ~75 `mogh_ui` symbols with selective overrides
- Custom `ThemeProvider` (Mantine tokens: color, typography, radius, spacing)
- `theme.scss` shim satisfying the global SCSS injection
- Re-skinned shared components, in priority order
- Pinning `mogh_ui` to an exact version

### Out of scope

| Excluded | Rationale |
|---|---|
| Any Rust code | Zero backend changes on this branch |
| `ui/src/router.tsx`, `ui/src/app/sidebar.tsx` | Owned by `feat/registry` |
| `ui/src/pages/registry/**`, `ui/src/lib/registry/**`, `ui/src/components/registry/**` | Owned by `feat/registry` |
| Rewriting imports across the 241 `mogh_ui` consumers | Rejected: would put fork diff on every import line upstream touches |
| Per-page layout/composition redesign | Deferred; v1 is theme-level |
| Replacing `mogh_ui` auth exports | Would break login (see §4) |
| Forking/vendoring `mogh_ui` wholesale | Would mean owning an unversioned design system **and** the auth layer |

---

## 3. Assumptions and open questions

**Assumptions**

- `mogh_ui@0.7.6` ships as source (implied by `optimizeDeps.exclude: ["mogh_ui"]` in `vite.config.ts`)
- Vite alias regex `/^mogh_ui$/` leaves subpath imports (`mogh_ui/index.scss`, `mogh_ui/theme.scss`) resolving to the real package
- Fork base is upstream `v2.3.0` (`97efa4808`)

**Open questions** — resolved by Phase 0 spikes. **Q2 is the one that can change the effort estimate.**

| # | Question | Resolved by | Impact |
|---|---|---|---|
| 1 | Does the alias round-trip (`mogh_ui` → shim → `mogh_ui_real`) resolve? | S1 | Blocks everything |
| 2 | How many variables does `mogh_ui/theme.scss` export, and can they be shimmed? | S2 | **S vs M effort for the whole track** |
| 3 | Do subpath SCSS imports still resolve under the exact-match regex? | S1 | Blocks build |
| 4 | Do any `mogh_ui` components read SCSS tokens directly rather than Mantine JS tokens? | S2 | Determines whether JS-only theming is sufficient |

---

## 4. Proposed design

### The core mechanism: build-level interception

Rather than rewriting imports, intercept the module specifier in the bundler:

```ts
// ui/vite.config.ts — resolve.alias is already an ARRAY, so this fits cleanly
{ find: /^mogh_ui$/,      replacement: path.resolve(__dirname, "./src/lib/ui") },
{ find: /^mogh_ui_real$/, replacement: path.resolve(__dirname, "./node_modules/mogh_ui") },
```

```ts
// ui/src/lib/ui/index.ts
export * from "mogh_ui_real";
// override one at a time, one line each:
// export { Section } from "./section";
```

Every existing `import { DataTable } from "mogh_ui"` now resolves to the shim, which forwards to
the real package until a symbol is overridden. **Zero source files touched; full incremental
control over all ~75 exports.**

> ⚠️ Use the **exact-match regex** `/^mogh_ui$/`, not the bare string `"mogh_ui"`. Vite string
> aliases match by prefix, which would break `mogh_ui/index.scss` (`main.tsx:18`) and
> `mogh_ui/theme.scss` (injected via `vite.config.ts`).

### ⚠️ There are TWO theme layers

This is the track's principal risk.

| Layer | Where | Replacement |
|---|---|---|
| **JS / Mantine tokens** | `ThemeProvider` from `mogh_ui`, fed by `themeAdditionalColors()` (`ui/src/lib/color.ts:4-10`), mounted at `ui/src/main.tsx:29` | One-line import swap to the local provider |
| **SCSS tokens** | `vite.config.ts` injects `@use "mogh_ui/theme.scss" as theme;` into **every** `.scss` file via `css.preprocessorOptions.scss.additionalData` | Requires a compatible `theme.scss` shim — a React provider alone does **not** cover this |

Owning theming fully means both. Spike S2 sizes the second one.

### Component shadowing priority

The ~75 exports are not equal in visual weight. Shadow in this order — the first seven cover
roughly 90 % of visual surface:

| Rank | Export(s) | Why |
|---|---|---|
| 1 | `Section` | Wraps nearly every content block |
| 2 | `Page` | Top-level page chrome |
| 3 | `DataTable`, `SortableHeader` | Every list view |
| 4 | `EntityHeader`, `EntityPage` | Resource page identity |
| 5 | `Config`, `ConfigItem`, `ConfigInput`, `ConfigList`, `ConfigSwitch` | All config forms |
| 6 | `StatusBadge` | State signalling everywhere |
| 7 | `MobileFriendlyTabs`, `MobileFriendlyTabsSelector`, `TabNoContent` | Tabbed navigation |
| 8+ | `ConfirmButton`, `SearchInput`, `CopyButton`, `InfoCard`, `FancyCard`, `StatBar`, `StatCell` | Diminishing returns |

### Do NOT touch

| Export group | Reason |
|---|---|
| `useAuthState`, `useManageAuth`, `useLoginOptions`, `setAuthUrl`, `LoginPage` | `mogh_ui` ships the **auth layer** (paired with `mogh_auth_client`). Re-export untouched — replacing these breaks login |
| `hexColorByIntention`, `ColorIntention`, `opacityColorsTuple` | Used in ~30 files as the semantic-color API. **Re-theme its output; do not change its signature** |
| Formatting utils (`fmtDate`, `fmtSizeBytes`, `filterBySplit`, `useSearchCombobox`, …) | Pure logic, no visual surface — pass through |

### Dependency hygiene

`mogh_ui` is a private, source-shipped, unversioned-internals package. An unexpected minor bump
mid-redesign can shift internals under the shim. Pin it:

```diff
- "mogh_ui": "^0.7.6",
+ "mogh_ui": "0.7.6",
```

---

## 5. File-by-file change plan

### Modified upstream — the entire conflict surface (3-4 files, ~6 lines)

| File | Change | Lines |
|---|---|---|
| `ui/vite.config.ts` | Two entries appended to the existing `resolve.alias` array | 2 |
| `ui/tsconfig.json` | `compilerOptions.paths` mirror of both aliases so `tsc` resolves them | 2 |
| `ui/src/main.tsx` | Swap `ThemeProvider` import from `mogh_ui` to the local provider | ~2 |
| `ui/package.json` | Pin `mogh_ui` to exact `0.7.6` (drop the caret) | 1 |

### Created — all new files

```
ui/src/lib/ui/
├── index.ts          # export * from "mogh_ui_real"; + selective overrides
├── theme.tsx         # custom ThemeProvider — Mantine tokens
├── theme.scss        # shim for the global additionalData injection
├── tokens.ts         # single source of truth: palette, type scale, radii, spacing
├── section.tsx       # ── shadowed components, added in priority order ──
├── page.tsx
├── data-table.tsx
├── entity-header.tsx
├── entity-page.tsx
├── config.tsx
├── status-badge.tsx
└── tabs.tsx
```

| File | Purpose |
|---|---|
| `docs/fork/ui-theme.md` | ✅ already committed (`fc1e34248`) |
| `docs/plans/planned/ui-theme-modernization/**` | this plan |

---

## 6. Dependency-ordered phases

| Phase | Deliverable | Depends on | Effort |
|---|---|---|---|
| **0** | Spikes: alias round-trip, `theme.scss` inspection | — | ~1 hr |
| **1** | Alias wiring + shim + custom `ThemeProvider` + token module | 0 (S1) | ~2 days |
| **2** | `theme.scss` shim | 0 (S2) | S or M — sized by S2 |
| **3** | Shadow shared components, priority order 1-7 | 1, 2 | ~1-2 wk |
| **4** | Full-page visual sweep + upstream merge drill | 3 | ~2 days |

Phase 3 is incremental and shippable at any point — each component can merge independently.

---

## 7. Acceptance criteria per phase

### Phase 0 — spikes

| # | Check | Pass threshold | Command |
|---|---|---|---|
| S1 | Alias round-trip resolves; subpath SCSS imports intact | `yarn build` exit 0 with both aliases + a trivial pass-through shim | `cd ui && yarn install && yarn build` |
| S2 | `theme.scss` surface enumerated | Every exported variable listed in `docs/fork/ui-theme.md`; verdict recorded as "shimmable: yes/no" | `wc -l ui/node_modules/mogh_ui/theme.scss` then read it |

**Gate:** S1 must pass before Phase 1. S2 must pass before Phase 2, and its outcome sets the
Phase 2 estimate.

### Phase 1 — alias + provider

| Check | Pass threshold | Command |
|---|---|---|
| Types resolve | exit 0 | `yarn tsc --noEmit` |
| Build | exit 0 | `yarn build` |
| App boots | dashboard renders, no console errors | `yarn dev` → load `/` |
| Tokens applied | at least one fork token (e.g. primary color) visibly differs from stock on the dashboard | side-by-side screenshot |
| Dark/light | both modes render; `ThemeToggle` switches | manual |
| Auth intact | login → dashboard succeeds | manual, logged-out session |

### Phase 2 — `theme.scss` shim

| Check | Pass threshold |
|---|---|
| Compiles | `yarn build` exit 0 with the shim replacing `mogh_ui/theme.scss` in `additionalData` |
| No missing variables | zero `Undefined variable` SCSS errors in the build log |
| Visual parity or better | scrollbars (`index.scss:15-18`), Monaco container, and body backgrounds render correctly in both modes |

### Phase 3 — component shadowing

For each shadowed component:

| Check | Pass threshold |
|---|---|
| Build | `yarn tsc --noEmit && yarn build` exit 0 after each override |
| Prop compatibility | no call-site changes needed anywhere in `ui/src` — the override keeps the original props contract |
| Visible change | side-by-side screenshot shows a deliberate difference from stock |
| Coverage | after rank 1-7, a sweep of dashboard / resource page / settings / updates shows no un-restyled shared chrome |

### Phase 4 — sweep + merge drill

| Check | Pass threshold |
|---|---|
| Page sweep | dashboard, one page per resource type (Server, Stack, Deployment, Build, Repo, Procedure, Action, Builder, Alerter, Sync, Swarm), settings (all tabs), updates, alerts, stats, terminals, login — all render correctly in both modes, no console errors |
| No Rust touched | `git diff --name-only main...feat/ui-theme -- '*.rs'` is empty |
| Ledger accurate | every non-new file in `git diff --name-only main...feat/ui-theme` appears in `docs/fork/ui-theme.md` |
| Merge drill | `git merge <upstream-tag>` conflicts confined to ledger files; `yarn install && yarn tsc --noEmit && yarn build` exit 0 |

---

## 8. Validation and verification

```bash
cd ~/Projects/komodo-ui/ui

yarn install                 # worktree starts with no node_modules
yarn tsc --noEmit
yarn build
yarn dev                     # visual verification at :5173

# no Rust on this branch
git diff --name-only main...feat/ui-theme -- '*.rs'          # expect empty

# ledger accuracy — every line printed must appear in docs/fork/ui-theme.md
git diff --name-only main...feat/ui-theme \
  | grep -v '^docs/\|^ui/src/lib/ui/'

# merge drill
git checkout upstream-main && git pull
cd ~/Projects/komodo-ui && git merge v2.4.0
cd ui && yarn install && yarn tsc --noEmit && yarn build
```

**No `run gen-client` needed** — this track adds nothing to the typeshare surface.
**No Rust build needed** — run Core from the main checkout and point this worktree at it via
`ui/.env.development` → `VITE_KOMODO_HOST=http://localhost:9120`.

---

## 9. Risks, regressions, rollback

| Risk | Likelihood | Mitigation | Rollback |
|---|---|---|---|
| **`theme.scss` shim harder than expected** | **Medium — top risk** | S2 sizes it before any commitment | Keep `mogh_ui/theme.scss` in `additionalData`, override JS tokens only. Track drops from M to S with reduced coverage |
| Alias breaks subpath SCSS imports | Medium | Exact-match regex `/^mogh_ui$/`; S1 catches it (build fails loudly) | Revert 2 alias lines |
| `mogh_ui` minor bump shifts internals | Medium | Pin exact `0.7.6` in Phase 1 | `yarn install` the pinned version |
| Shadowed component drops a prop used somewhere in the 241 files | Medium | `tsc --noEmit` after every override catches it at compile time | Revert that one `export` line in the shim |
| Replacing an auth export breaks login | Low | Explicit do-not-touch list in §4 and in the ledger | Revert that export line |
| A `mogh_ui` component reads SCSS tokens directly, so JS theming looks half-applied | Medium | S2 investigates; Phase 2 shim covers it | Accept partial coverage, or shadow that specific component |
| Upstream reworks `vite.config.ts` or `main.tsx` | Low | Only ~6 lines, all in the ledger | Re-apply the alias entries and the provider swap |

**Full rollback:** remove the 2 alias entries from `vite.config.ts`, the 2 `paths` entries from
`tsconfig.json`, and revert the `main.tsx` import. `ui/src/lib/ui/**` becomes dead code that can
be deleted or left in place. The app returns to stock `mogh_ui` styling immediately. **Each
shadowed component is independently revertible by deleting one line from the shim's `index.ts`.**

---

## 10. Notes

- The interception design is what keeps the two tracks independent: registry pages on
  `feat/registry` import from `mogh_ui` exactly like every existing page, so when this track's
  alias lands, **registry pages are re-skinned with zero edits on either branch** — in either
  merge order.
- The `sed`-across-241-files approach was considered and explicitly rejected. Recording that here
  so a future reader knows the alias indirection is deliberate, not accidental.
