---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Round 1 fixer report

## Changes

- **F1** (commit `16fd37cac`): took the review's way (a).
  The `typescript` row now sets `npm_config_cache=~/.npm/agent-sessions` beside `npm_config_yes=false`.
  npx keeps its installs under `<cache>/_npx`, and with `yes` off nothing fills the new one unasked.
  The cost the review named, a moved cache for every command of a session, is written as a bound in `docs/typescript-hub.md`.
  Verified on npm 9.2.0 with a temporary test, removed before the commit, that seeded a stand-in `tsc` into a throwaway home's `_npx`:
  `yes=false` alone ran it, the row's settings ended in `npm ERR! canceled`, and a local `node_modules/.bin/tsc` still ran.
- **F2** (same commit): rewrote the statements in `docs/typescript-hub.md`, `docs/languages.md`, the `languages.yaml` comment,
  the study's preamble and `docs/research/README.md`. None claims that npx names the missing package.
- **F3** (commit `56db7aae0`): `sessionEnv` warns on a gate config that fails to load and returns the env module's variables.
  Updated its doc comment and the summary's design-decision bullet.
- **F4** (commit `16fd37cac`): `docs/languages.md` states the reach the code gives.
- **F5** (no change of its own, resolved by F3): a gate config failure no longer reaches that warning, so its text stays, as the `fix` key says.

Red checks:

- `TestShipped_SessionSettingsOfEachRow` and `TestGeometryOverRealHub` with the cache entry removed from the row:
  both failed on the missing `npm_config_cache`.
- `TestGeometryOverRealHub` with the `~/` expansion removed: failed on the literal `~/.npm/agent-sessions`.

Last gate: tier1 over `internal/hubgeom`, `internal/langtable` and `internal/reedengine` passed.

Not verified: that a session launched inside tenter can write `~/.npm/agent-sessions`,
and how an npm other than 9.2.0 treats the settings.

## Self-check

Commit `472f9351e`.

- fix-code-correctness, LOW, a literal `~` reaches programs that read `npm_config_cache` themselves: fixed.
  `hubgeom` expands a row setting's leading `~/` before export.
- fix-code-consistency, LOW, the no-cached-package claim lacks its exceptions: fixed.
- fix-code-consistency, LOW, the summary still speaks of one setting: fixed.
- fix-proposal, LOW, a tool cached only in `~/.npm` now fails under a bare npx and no bound says so: fixed.

## Disputed

## Deferred

## Rulings
