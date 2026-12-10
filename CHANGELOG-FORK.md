# CHANGELOG (fork)

Changelog for the `Pechynho/ux-live-component` fork. Upstream changes are
tracked in [CHANGELOG.md](CHANGELOG.md). Composer consumers reference the fork
via `dev-3.x` (always the latest commit); the versions below refer to
`assets/package.json`.

## 3.8.1-pechynho

- Sync with upstream `3.8.1` and the later `3.x` fixes. Upstream now escapes
  the ids of `data-live-preserve` elements with `CSS.escape()` itself
  (symfony/ux#4456), so the fork's `[CUSTOM]` markers on those two lines are
  gone; the fork still escapes the id of the restored placeholder.
- Upstream sync workflow: `gh pr list`/`gh pr create` now pass `--repo`, so the
  conflict PR is opened in the fork and not attempted against upstream.

## 3.7.2-pechynho

- Sync with upstream `3.7.2` (no changes to the fork's TypeScript sources;
  `assets/dist/` is unchanged).

## 3.7.0-pechynho

- Sync with upstream `3.7.0`, which now contains symfony/ux#3537 (the
  `Component` is rebuilt when the controller reconnects with different props).
  The fork's own `connect()` fix was dropped in favour of upstream.

## 3.6.1-pechynho

- Sync with upstream `3.x`, which now contains our PRs symfony/ux#3923
  (the queued request is sent after an error response) and symfony/ux#4024
  (a child component with an explicit `id` keeps it when its props change).

## 3.6.0-pechynho

- Sync with upstream `3.6.0`, which now contains our PR symfony/ux#3930
  (`ComponentHooks` exported from the package entry point). The fork keeps
  its per-hook aliases (`RequestStartedHook`, …) on top of it.
- Tooling follows upstream (TypeScript 6, Vitest 5); `vite` added as a dev
  dependency (Vitest 5 peer, provided by the monorepo root upstream) and the
  tsup dts build silences the TypeScript 6 `baseUrl` deprecation.

## 3.5.4-pechynho

- Sync with upstream `3.x`, which now contains our PRs symfony/ux#3928
  (LiveUrl does not rewrite the URL after a navigation), symfony/ux#3927
  (`getAttribute('id')` instead of `.id`, forms with an `id` field) and
  symfony/ux#4022 (deterministic id counters reset between requests). The
  fork's own LiveUrl guard and its test were dropped in favour of upstream,
  which additionally keeps the URL update after a jump to an anchor.
- `data-live-preserve` restore: use the `id` attribute (not the `.id`
  property) when marking a preserved element as handled.

## 3.5.3-pechynho

- Sync with upstream `3.x`, which now contains our PRs symfony/ux#3922
  (`render:started` in `ComponentHooks`), symfony/ux#3924 (children inside
  `data-skip-morph` are not fingerprinted) and symfony/ux#3926 (the loading
  state always finishes after an error response). The fork's own versions of
  these changes were dropped in favour of upstream.
- `response:error`: `controls.resetLoadingState` is now a deprecated no-op
  (kept so applications that set it still type-check).

## 3.5.2-pechynho

- `request:started`: new `controls.shouldSend` flag (the name used in upstream
  PR symfony/ux#3929); `controls.abortRequest` still works but is deprecated.
  Fix: the promise of a canceled request (`render()`, `action()`, `set()`) now
  resolves with the response of the next request (before it never resolved).
- LiveUrl guard now compares the history entry key (Navigation API) instead of
  a global `popstate`/`turbo:visit` counter, as in upstream PR symfony/ux#3928.
  Fixes URL updates being dropped when a response arrived after `turbo:visit`
  but before Turbo replaced the page.
- CLAUDE.md: inventory of all differences from upstream (file:line, upstream
  PR/issue, when to remove), links to the upstream PRs #3922-#3931.

## 3.5.1-pechynho

- Sync with upstream `v3.5.1` (Idiomorph 0.7.4, `LiveResponse::remove()`,
  file downloads from a LiveAction, external `id` mutation tracking, …).
  Upstream rewrote the history of the `3.x` split, so the automatic sync
  workflow could not merge (every file conflicted as add/add); the rewritten
  `v3.1.0` commit (tree-identical to the one previously merged) was recorded
  with `-s ours` and upstream was then merged on top.
- Custom `data-live-preserve` innerHTML-restore fix re-applied onto the new
  upstream `morphdom.ts` (now wrapped in the external-id `try/finally`).
- `tsconfig.json` aligned with upstream (`strict`, `noUnusedLocals`, target
  ES2022 — the dist now uses native class fields like upstream's); fixed the
  two resulting type errors.
- Sync workflow now fails loudly on rewritten upstream history or when the
  conflict PR cannot be created; actions bumped to Node 22.

## 3.0.1-pechynho

- Fix `X-Live-Url` being applied via `history.replaceState` after the user
  navigated away: a late live response (deferred/lazy render, polling, slow
  server) could rewrite the URL of the history entry the user navigated to.
  The URL update is now skipped when a navigation (`popstate`, `turbo:visit`)
  happened while the request was in flight, or when the component element is
  no longer connected to the document. The rest of the response processing
  (re-render, hooks) is unchanged.
- Standalone unit test setup (`vitest.config.mjs`, `test/setup.js`,
  `yarn test:unit`, `make assets-test`) — upstream's monorepo test runner is
  not available in the fork.

## 3.0.0-pechynho

- Initial fork release on top of upstream `3.x`:
  - `Component.request()` — standalone live action request returning the raw
    `Response` without a re-render
  - `request:started` hook `controls.abortRequest`
  - `response:error` hook `controls.resetLoadingState`
  - `render:started` hook added to the `ComponentHooks` type
  - Exported TypeScript types for all hook callbacks
  - Fix `data-live-preserve` losing DOM state when a parent element's `id`
    changed between re-renders
  - Standalone build setup (tsup) and daily upstream sync workflow
