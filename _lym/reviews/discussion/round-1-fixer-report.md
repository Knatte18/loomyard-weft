---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The row keeps `dir_suffixes: []`. A `dir_suffixes` entry makes every source file under such a directory a test file of the row (internal/langtable/langtable.go:387, IsTestFile at :420), so D9 would select helpers under `test/` as test files. D8's import reader now names the test-side files and directories, and D10's shared helper takes its rule from the reader, not from `pythonimpact.ConftestName`."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed-differently
    reason: "Node is absent here, so D12's layout is pinned from the nodejs/node repository's install script and its Makefile's `binary` target, cited by URL, not from a listing of an official tarball. The TypeScript modules reference lists no `.jsx` onto `.tsx` substitution, so D9 drops that claim. `.vitest` stays in D2, since vitest's `json`, `junit` and `html` reporters write there (vitest.dev reporters page, v5.1.2)."
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed-differently
    reason: "The run-preparation method returns `npm_config_cache` itself, and npm-lock's `settings` returns none, because `settings(root string)` gets the cache root alone (internal/farmserve/dotnet.go:91, internal/farmserve/python.go:67) and cannot name a path under the run's temp directory, as the proposed `settings` would have to."
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed
---

# Round 1 fixer report

F1 is `decision`-class and went to the parent, so this report leaves it out.
Every change is in `_lym/discussion/decision-record.md` unless it names `support-log.md`.

## Changes

- F2: D2's `gate.build` is now `npm ci --ignore-scripts && npx tsc --noEmit` with `shared_build: true` on the vitest tiers.
  It makes `node_modules` locally and installs offline on the farm, so D14 drops its install step.
  D1, D14, Constraints, the D14 criterion, D17's bullets and the D17 Review criterion follow.
- F3: in D13, `Version` folds the version and the hex sha512 together, as `WheelVersion` does, so the wire keeps its shape.
  D14 gives the content path as the held files and makes the content file its own held marker.
- F4: D10 step 2 now counts a failing or erroring testsuite of the file as red.
  D10 says vitest's docs leave the load-failure recording open, and states the bound that an unrecorded load failure reads unjudged.
  D17's hub bullet and the D10 criterion, which names the load-failure recording, carry it.
- F5: D10 states today's behaviour with `buildsFirst` and `checkoutRoot` as evidence,
  says that reading the field stops Python red-first's build while .NET keeps its build,
  and the D10 criterion checks that a Python red-first run with a `shared_build` tier runs no build.
- F6: D3's wire sentence now names `JUnitResults` alone.
  Each counter declaration states its placement facts, and `farmcore.RunFacts` carries those facts in place of `VSTest` and `JUnitResults`, set in `farmroute.go`.
- F7: D5 names the callers in `targetdirs.go` and `resign.go`.
  The `targetdirs.go` fallback goes behind the plan kind, and `resign.go` reaches the parse through the csharp kind's re-sign code.
- F8: fixed differently; see the frontmatter.
  D8's reader also names test-side files and directories, and D10 gives TypeScript's: `test`, `tests` and `__tests__`.
- F9: D10 states the vitest-root bound, `root`, `test.projects` or a workspace file, and an unjudged message names the root.
  D17's bullet and the D10 criterion carry it.
- F10: D9 goes Whole when any `tsconfig*.json` at or below the tier dir, outside `tool_paths`, sets `paths` or `baseUrl`.
  The D9 criterion gains a nested alias tree.
- F11: D11 passes `--passWithNoTests` on narrowed invocations only, citing the vitest CLI page.
  `support-log.md` Turn 3 is corrected to match.
- F12: D13 reads every key with a `node_modules/` segment at any depth and skips the root and workspace entries.
  The D13 criterion gains a nested workspace dependency.
- F13: fixed differently; see the frontmatter.
  D9 cites the TypeScript modules reference and states Vite's `resolve.tsconfigPaths` and `resolve.alias`, with the bound for Vite-only aliases.
  D12 cites Node's build scripts, and D2 cites vitest's reporters page for `.vitest`.
- F14: D12 states the self-contained-binary bound.
- F15: fixed differently; see the frontmatter.
  D14 adds a run-preparation seam that creates `<temp>/npm-cache/_cacache` and its `content-v2` link.
- F16: D14 says a kept tree holds the installed `node_modules` as build output, so its reuse installs nothing, and accepts the RAM copy as a stated cost.
- F17: D6 names both old locations. The hub removes `<farm dir>/wheels`, and a shared cache directory, which is a test option, keeps its old namesake.
- F18: D14's sentence is reworded. The marker orders eviction, and the held slots keep trim away.
- F19: D13 adds a local cause naming the entry and the registry host for a 401 or 403 fetch.
- F20: D15 limits the claim to `548bf08`, and the alphabet part reads v0.5.0 to v0.6.0 when it bumps the pin.
- F21: the D3 criterion's farm test uses a stand-in script that copies a recorded vitest JUnit file to its `--outputFile.junit=` path.
- `support-log.md` gains a Round 1 entry under Review rounds.

No test was added or changed: the target is a decision record, so the red-check rule does not apply.

- Gate repair: the gate's `citation-path-missing` finding flagged D12's backticked `tools/install.py`, a path in Node's repository, not in this one.
  D12 and `support-log.md` now cite Node's install script and Makefile by their GitHub URLs.

## Self-check

- fix-consistency, LOW, the auto-mode assumption about scripts off was stale after D14 changed: fixed. It now reads "The documented build installs with scripts off".
- fix-consistency, LOW, D6's `settings` rule said nothing about the run-preparation seam: fixed. D6 now names the seam for per-run directories.
- fix-claims, LOW, the support log said "every file" where only source files count: fixed.
- fix-claims, LOW, D10's "leaves the run no JUnit file" was an unverified tool claim: fixed. It is merged with fix-way-forward 1 below.
- fix-way-forward, MEDIUM, red-first without `node_modules` failed with no cause named: fixed. D10 now fails before the run with a cause naming the missing `node_modules` and a build-running gate call.
- fix-way-forward, LOW, D12's bound named no way forward: fixed. It now names an official tarball, `farm: false` or `gate.farm.toolchains`.
- fix-way-forward, LOW, a vitest tier without `shared_build` lacked a stated bound: fixed. D2 states the bound, and D17 requires `shared_build` on every vitest tier.
- fix-proposal, MEDIUM, the root-mismatch message also fired on an unrecorded load failure: fixed. The root cause is named only when testcases exist and none matches; otherwise the message names the load-failure bound.

## Disputed

None.

## Deferred

None.

## Rulings

None.
