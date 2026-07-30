# FORK LEDGER — UI + Theme Track

**Branch:** `feat/ui-theme` → merges into `main`
**Worktree:** `~/Projects/komodo-ui` (shares `.git` with `~/Projects/komodo`)
**Purpose:** Own the visual identity — custom theme tokens and re-skinned shared components —
without rewriting imports across the codebase.

This file is the authoritative list of every **upstream file** this track modifies. When an
upstream merge conflicts, check this list first: if the conflicting file is here, it's one of
our integration seams. If it isn't, the conflict is unrelated to this track.

---

## Scope boundary

This track owns look-and-feel **only**. It deliberately does NOT touch:

- Any Rust code — zero backend changes
- `ui/src/router.tsx`, `ui/src/app/sidebar.tsx` — owned by `feat/registry`
- Registry pages/components (`ui/src/pages/registry/**`, `ui/src/lib/registry/**`) — owned by `feat/registry`
- Page-by-page layout redesign — **v1 is theme-level only** (tokens + shared components).
  The shim makes escalating to per-page redesign possible later, incrementally.

**The 241 files that import `mogh_ui` are NOT modified.** Interception happens via a build
alias, so upstream merges to any of those files stay clean. Rewriting imports with `sed` was
explicitly considered and **rejected** — it would have put our diff on every import line
upstream ever touches.

---

## Upstream touchpoints — 3 files, ~6 lines

| # | File | Change | Lines | Upstream churn |
|---|---|---|---|---|
| 1 | `ui/vite.config.ts` | Two entries added to the existing `resolve.alias` **array**: `/^mogh_ui$/` → `./src/lib/ui`, and `mogh_ui_real` → `./node_modules/mogh_ui` | 2 | LOW |
| 2 | `ui/tsconfig.json` | `compilerOptions.paths` mirror of both aliases so `tsc` resolves them | 2 | LOW |
| 3 | `ui/src/main.tsx` | Swap the `ThemeProvider` import from `mogh_ui` to the local provider (line ~6 / ~29) | ~2 | LOW |

### Critical detail: the alias must be an exact-match regex

Use `/^mogh_ui$/`, **not** the bare string `"mogh_ui"`. Vite's string aliases match by prefix,
which would break these two subpath imports that must keep resolving to the real package:

- `ui/src/main.tsx:18` — `import "mogh_ui/index.scss"`
- `ui/vite.config.ts` — `css.preprocessorOptions.scss.additionalData: '@use "mogh_ui/theme.scss" as theme;'`

---

## ⚠️ There are TWO theme layers, not one

This is the single biggest risk in this track and the easiest thing to miss.

1. **JS/Mantine tokens** — `ThemeProvider` from `mogh_ui`, fed by `themeAdditionalColors()`
   (`ui/src/lib/color.ts:4-10`). Replacing this is a one-line swap in `main.tsx`.
2. **SCSS tokens** — `vite.config.ts` injects `@use "mogh_ui/theme.scss" as theme;` into
   **every** `.scss` file via `additionalData`. Any SCSS referencing `theme.$*` still resolves
   against `mogh_ui`, regardless of the React provider.

**Owning theming fully requires a compatible `theme.scss` shim, not just a React provider.**
Read `ui/node_modules/mogh_ui/theme.scss` and enumerate every exported variable before starting
— that inspection determines whether this track is S or M effort.

---

## New files owned by this track (zero conflict surface)

```
ui/src/lib/ui/
├── index.ts        # export * from "mogh_ui_real";  + selective overrides, one line each
├── theme.tsx       # custom ThemeProvider — Mantine tokens (color/type/radius/spacing)
├── theme.scss      # shim satisfying the global additionalData injection
├── section.tsx     # shadowed components, added incrementally in priority order:
├── page.tsx        #   Section, Page, DataTable, EntityHeader/EntityPage,
├── data-table.tsx  #   Config*, StatusBadge, MobileFriendlyTabs*
└── …
```

The shim re-exports all ~75 `mogh_ui` symbols, then overrides them one at a time:

```ts
export * from "mogh_ui_real";
// export { Section } from "./section";   // uncomment as each is shadowed
```

---

## Do NOT touch

| Export group | Reason |
|---|---|
| `useAuthState`, `useManageAuth`, `useLoginOptions`, `setAuthUrl`, `LoginPage` | `mogh_ui` also ships the **auth layer** (paired with `mogh_auth_client`). Re-export untouched — replacing these breaks login. |
| `mogh_ui/index.scss`, `mogh_ui/theme.scss` subpath imports | Must keep resolving to the real package (see exact-match regex above) |

---

## Hard requirement: pin the dependency

`mogh_ui` is a **private, source-shipped** package (note `optimizeDeps.exclude: ["mogh_ui"]`
in `vite.config.ts`). An unexpected minor bump mid-redesign can shift internals under the shim.

Change `ui/package.json` from `"mogh_ui": "^0.7.6"` to an exact `"mogh_ui": "0.7.6"`.

> This is a 4th upstream touchpoint if adopted — a one-character edit (dropping `^`).
> Recorded here separately because it's a dependency-hygiene decision, not an architectural seam.

---

## Worktree notes

`node_modules`, `target/`, and `.dev` are gitignored, so this worktree starts with none of them:

```bash
cd ~/Projects/komodo-ui/ui && yarn install
```

For pure UI work, **skip building Rust here** (a second `target/` costs several GB). Instead run
Core from the main checkout and point this worktree's dev server at it via
`ui/.env.development` → `VITE_KOMODO_HOST=http://localhost:9120`.

A branch can only be checked out in one worktree at a time — `git checkout feat/ui-theme` in the
main checkout will be refused while this worktree holds it. That's intentional protection.

---

## Sync procedure

```bash
git checkout upstream-main && git pull          # refresh pristine mirror from moghtech
cd ~/Projects/komodo-ui
git merge v2.4.0                                # merge a TAG, not the moving tip
# expect conflicts only in the 3 files above
cd ui && yarn install && yarn tsc --noEmit && yarn build
```

No Rust build needed for this track. `run gen-client` is unnecessary — this track adds nothing
to the typeshare surface.

---

## Verify before building on this design

| # | Assumption | Test |
|---|---|---|
| 1 | Alias round-trip resolves (`mogh_ui` → shim → `mogh_ui_real`) | Add both aliases, `yarn build` |
| 2 | `theme.scss` shim is feasible | `yarn install`, then read `ui/node_modules/mogh_ui/theme.scss` |
| 3 | Subpath imports still resolve under the exact-match regex | `yarn build` — failure surfaces as a missing-SCSS error |

Items 1-3 are ~30 minutes combined and gate the entire track. **Do them first.**

---

## Branch topology

| Branch | Tracks | Checkout | Role |
|---|---|---|---|
| `main` | `origin/main` | `~/Projects/komodo` | Final destination |
| `feat/registry` | `origin/feat/registry` | — | Registry track |
| `feat/ui-theme` | `origin/feat/ui-theme` | `~/Projects/komodo-ui` (worktree) | **This track** |
| `upstream-main` | `upstream/main` | — | Pristine moghtech mirror |

`upstream` remote has its push URL set to `DISABLED_read_only_remote` — accidental pushes to
the original repository fail immediately.
