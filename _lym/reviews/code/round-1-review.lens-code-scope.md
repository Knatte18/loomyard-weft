```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the T15 goal points and the Added-after-Discussion entries. This lens has no findings.

**Per change, the decision it traces to**

- `farmlisten/npmlock.go` builds the D13 goal points:
  - `readLockedTarballs` and `lockedTarballs` read v2 or v3 locks at any `node_modules/` depth and skip the root, workspace, link and `inBundle` entries.
  - `npmPlatformList.allows` and `hubNodeArch` skip entries by `os`, `cpu` and `libc`.
  - The lock requires an `https` URL and a `sha512` integrity, and gives local causes for an absent or version 1 lock, a non-registry source and no sha512.
  - `fetchTarball` gives the 401/403 cause and fetches into `fetched/npm-lock` with the sha512 check.
  - `npmLockDependencies` registers the hub kind (Exports).
- `farmlisten/language.go` registry entry: the "npm-lock's hub kind, called through `hubDependencyKinds`" export.
- `farmlisten/dependencies.go` (`fileDigest`, `fetchStatusError`, `fetchFile`, `writeWhole`, `DependencySource.Client`) and the matching `uvlock.go` edits: forced by the D13 fetch. The tarball fetch reuses the wheel fetch, and the hub test needs `Client` to reach a TLS stand-in registry, since D13 requires `https`. The uv-lock path itself gains nothing new.
- `farmwire/dependency.go` (`NPMTarballVersion`, `NPMContentFile`, `npmHeldFiles`, `isNPMContentFile`, the layout entry):
  - The npm version fold traces to D13 ("the farmwire function folding version and hex digest into Version").
  - The `_cacache/content-v2/sha512/<2>/<2>/<rest>` layout and "the content file is its own marker" trace to D14.
- `farmserve/node.go` `npmLockDependencies` builds D14:
  - `cacheDirNames`, `cache`, `cachePath` and the empty `settings`.
  - `cacheItems` for trim and `markUsed` through `usageMarker`.
  - `prepareRun`, which creates `<temp>/npm-cache/_cacache/content-v2` as a link and returns `npm_config_cache`.
- `farmserve/language.go` (the `runPreparer` interface, `language.prepareRun`, the registry entry): D14's run-preparation seam and the `serverDependencyKinds` export.
- `farmserve/runner.go` calls `prepareRun` before the attempt runs.
  - This traces to the Exports point "the run-preparation method, called by farmserve's run setup".
  - Exports names `runsession.go`, but `runsession.go`'s `run`/`runCommands` reaches the run through `startRunner` → `RunRunner` → `runRequest`, where the temp directory is created (`runner.go:128`).
  - The kept-build path (`runsession.go:138`) also goes through `runCommands`, so every path runs the preparation first.
  - The location differs, but the goal point is built on the run's own setup path. No finding.
- `langtable/langtable.go`, `languages.yaml` and `langtable_test.go`: D14, "the kind declared in langtable and the typescript row's farm dependencies set to npm-lock".
- `langtable/literalscan_enforcement_test.go` exemption: forced. `npmlock.go` spells `package-lock.json`, which PATTERN-language-table's literal scan requires to sit in exempt kind code.
- `pattern/PATTERN-sole-parsers.md` line: the goal point "PATTERN-sole-parsers' background lists the package-lock.json parser".
- `testdata/npmlock/vitest-workspace.package-lock.json` and `README.md`: D13 "recorded lock cuts named in a sources file". The README format is outside this lens (handler / code-tests).
- `farmlisten/npmlock_test.go`, `farmlisten/export_test.go`, `farmwire/dependency_test.go`, `farmserve/language_test.go` (new rows, `TestMarkHeldDependenciesUsed` made table-driven), `farmserve/trim_test.go` row and `farmserve/npmlock_integration_test.go`: forced tests of D13 and D14 and their acceptance criteria.
- Docs: `docs/gate-farm.md`, `docs/languages.md` row, `gatecli/farmdoc.go`, and the `doc.go` lines of `farmlisten`, `farmserve` and `farmwire`. All are forced, because the traced changes leave them stale otherwise.

**Per decision, the changes that build it**

- D13, hub side: `npmlock.go`, `language.go` registry, the shared fetch in `dependencies.go`, the farmwire fold, the recording and `npmlock_test.go`.
- D14, farm side: farmwire layout, `node.go`, the farmserve `language.go` seam, the `runner.go` call, the langtable kind and row, and the integration test.
- Exports: the three registries and the seam call, all built (the call site is in `runner.go`, as explained above).
- PATTERN-sole-parsers background: built.
- Added after Discussion (parent, F1 Choice B): there was nothing in the diff to build. Its stated fallback (3) appears in the code: an empty `libc` list admits the farm, so the `-musl` packages are sent. `npmlock_test.go`'s x64 row pins this.
- Added after Discussion (arbiter, F1): the fallbacks are the record's to state. The pins exist: the D14 integration test covers facts 1 and 2, and the D13 recording covers fact 3. Fact 4 belongs to D11, outside this part.

**Findings**

None. Every change traces to a goal point or is forced by one, and every goal point and Added-after-Discussion entry has a change that builds it.

**Tool calls**

1. `grep` of `internal/farmserve/runsession.go` for its functions and build-key path. The manifest did not include `runsession.go`, and I needed it to judge the Exports call-site claim.

No throwaway repositories created.
