# TODO — UI + Theme Modernization

Branch `feat/ui-theme` · Worktree `~/Projects/komodo-ui` · Ledger `docs/fork/ui-theme.md` · Plan `PLAN.md`

---

## Phase 0 — spikes (~1 hr, gates everything)

- [ ] `cd ~/Projects/komodo-ui/ui && yarn install` (worktree starts with no `node_modules`)
- [ ] Create `ui/.env.development` → `VITE_KOMODO_HOST=http://localhost:9120`
- [ ] **S1** — alias round-trip:
  - [ ] add `/^mogh_ui$/` → `./src/lib/ui` and `/^mogh_ui_real$/` → `./node_modules/mogh_ui` to `vite.config.ts`
  - [ ] add matching `paths` to `tsconfig.json`
  - [ ] create trivial `ui/src/lib/ui/index.ts` → `export * from "mogh_ui_real";`
  - [ ] `yarn build` exit 0
  - [ ] confirm `mogh_ui/index.scss` and `mogh_ui/theme.scss` still resolve
- [ ] **S2** — `theme.scss` inspection:
  - [ ] read `ui/node_modules/mogh_ui/theme.scss`
  - [ ] enumerate every exported variable into `docs/fork/ui-theme.md`
  - [ ] record verdict: shimmable yes/no, and Phase 2 estimate S or M
  - [ ] check whether any `mogh_ui` component reads SCSS tokens rather than Mantine JS tokens

## Phase 1 — alias wiring + custom ThemeProvider

- [ ] Pin `mogh_ui` to exact `0.7.6` in `ui/package.json` (drop the caret)
- [ ] `ui/src/lib/ui/tokens.ts` — palette, type scale, radii, spacing (single source of truth)
- [ ] `ui/src/lib/ui/theme.tsx` — custom `ThemeProvider` wrapping Mantine's, consuming `tokens.ts`
- [ ] Preserve the `additionalColors` contract from `themeAdditionalColors()` (`ui/src/lib/color.ts:4-10`)
- [ ] Swap the `ThemeProvider` import in `ui/src/main.tsx`
- [ ] `yarn tsc --noEmit && yarn build` clean
- [ ] Dashboard boots, no console errors
- [ ] Light **and** dark mode render; `ThemeToggle` still switches
- [ ] Login flow works (auth exports untouched)
- [ ] Screenshot dashboard side-by-side vs stock — a token difference is visible

## Phase 2 — theme.scss shim

- [ ] `ui/src/lib/ui/theme.scss` — implement every variable enumerated in S2
- [ ] Point `vite.config.ts` `css.preprocessorOptions.scss.additionalData` at the shim
- [ ] `yarn build` — zero `Undefined variable` SCSS errors
- [ ] Verify `ui/src/index.scss` consumers still work: xterm scrollbars (`:15-18`), Monaco container, body backgrounds (both modes)
- [ ] If S2 verdict was "not shimmable": revert to `mogh_ui/theme.scss`, note reduced coverage in the ledger, proceed

## Phase 3 — shadow shared components (priority order)

- [ ] 1. `Section`
- [ ] 2. `Page`
- [ ] 3. `DataTable` + `SortableHeader`
- [ ] 4. `EntityHeader` + `EntityPage`
- [ ] 5. `Config` + `ConfigItem` + `ConfigInput` + `ConfigList` + `ConfigSwitch`
- [ ] 6. `StatusBadge`
- [ ] 7. `MobileFriendlyTabs` + `MobileFriendlyTabsSelector` + `TabNoContent`
- [ ] After each: uncomment its `export` in `ui/src/lib/ui/index.ts`, then `yarn tsc --noEmit && yarn build`
- [ ] After each: confirm no call-site changes were needed anywhere in `ui/src`
- [ ] Re-theme `hexColorByIntention` output **without** changing its signature (~30 consumers)
- [ ] Optional rank 8+: `ConfirmButton`, `SearchInput`, `CopyButton`, `InfoCard`, `FancyCard`, `StatBar`, `StatCell`

## Phase 4 — sweep + merge drill

- [ ] Visual sweep, both light and dark:
  - [ ] dashboard
  - [ ] one page per resource type: Server, Stack, Deployment, Build, Repo, Procedure, Action, Builder, Alerter, Sync, Swarm
  - [ ] settings — every tab (Variables, Tags, Builders, Alerters, Providers, Users, Onboarding)
  - [ ] updates, alerts, stats, terminals, containers
  - [ ] login (logged-out session)
- [ ] `git diff --name-only main...feat/ui-theme -- '*.rs'` is empty
- [ ] Reconcile `docs/fork/ui-theme.md` against actual diff
- [ ] Merge drill: `git merge <upstream-tag>` → conflicts only in ledger files
- [ ] `yarn install && yarn tsc --noEmit && yarn build` green after merge

## Do NOT do on this branch

- [ ] ~~Touch any `.rs` file~~
- [ ] ~~Touch `ui/src/router.tsx` or `ui/src/app/sidebar.tsx`~~ (owned by `feat/registry`)
- [ ] ~~Touch `ui/src/pages/registry/**`, `ui/src/lib/registry/**`, `ui/src/components/registry/**`~~
- [ ] ~~Replace `useAuthState`, `useManageAuth`, `useLoginOptions`, `setAuthUrl`, `LoginPage`~~ (breaks login)
- [ ] ~~`sed` imports across the 241 `mogh_ui` consumers~~ (rejected by design)
- [ ] ~~Per-page layout redesign~~ (deferred past v1)
