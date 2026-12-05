```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each changed signature, output, message or behaviour, I traced what calls, reads, asserts or documents it.

**Per change, the set found and whether it is covered**

1. **`configengine.Dirs.NoBoard` and the new `missingBaseError` branch** (`internal/configengine/layers.go:45`, `config.go:420`)
   - Every `configengine.Dirs{…}` literal in `internal/` and `cmd/` uses named fields, so none breaks. A string field keeps `Dirs` comparable. **Covered.**
   - The package doc `internal/configengine/doc.go` is updated. **Covered.**
   - Tests asserting the "run \"lym config reconcile\"" refusal: none besides the fabriccli test the diff extends. **Covered.**
   - Other resolvers that leave `Board` empty when the Bolt checkout is missing: only `fabricengine.ConfigDirs` uses `existingDirOrLog(fabriclayout.BoltDir(...))`. Every other site passes the Bolt dir as is. **Covered.**
2. **`fabricengine.ConfigDirs` now sets `NoBoard`** (`junctionnames.go:58-66`)
   - Callers: `battencli/wire.go:1638` reads `.Board` only, and `cleanupcli/segments.go:137` loads through it. Both are unaffected beyond the better message. **Covered.**
   - Its doc comment is updated. **Covered.**
3. **`RefuseHubWithoutBolt` now names the old layout; `hubReplacementClone` is extracted** (`clone.go:113-190`)
   - Caller `fabriccli/fabric.go:668`. Its comment at `fabric.go:665-666` still says only "A hub a killed clone left without its Bolt repository", though the refusal now also covers the old layout. **Stale comment (finding 1).**
   - The test `reconcile_missingbolt_integration_test.go` is updated. The file header of `clone.go` is updated. **Covered.**
4. **`countCommitsOriginLacks` tag-tree rule and its FETCH_HEAD fetch** (`clone.go:665-757`)
   - It is reached from `hubWorkOriginLacks`, whose callers are `checkResetTarget` (`clone.go:457`), `RefuseHubWithoutBolt` (`clone.go:178`) and `readStandingHub` (`cloneflow.go:190`). So the new fetch also runs in the reconcile refusal and in a plain clone over a standing hub, not only in `--reset`. No doc or rule names those paths as fetch-free. **Covered**; the handler or correctness lens should judge whether a fetch belongs in those reads.
   - The unlocked-fetch allowlist (`remoterefslock_test.go:22`) gains the entry, with the same `--refmap=` reason as the existing `remoteleftover.go` entry.
   - The `FetchUnderHeldRemoteRefs` doc (`gitrepo/remoterefslock.go:90-93`) already admits a FETCH_HEAD-only fetch, so `PATTERN-gitrepo-client-boundary` is met. **Covered.**
   - `HasCommit`, `CommitTree` and `ForEachRef` are existing typed methods, so fabric parses no git output. **Covered.**
5. **`lymdirs.OldLayoutBoardDirName`** (`lymdirs/dirs.go:21-23`)
   - The package doc (`lymdirs/doc.go:8`) is updated.
   - `PATTERN-lym-files` holds, since the name is declared in `lymdirs`. Both production (`clone.go`) and the test use the constant, not the literal. **Covered.**
6. **`runprofile.ReinterpretFlatProfiles` and `PerRecipeBlocksReinterpretationID`**
   - The `configreg.go:181` registration and the `configreg_test.go:116` ID order are updated. The test name `…JacquardBlocksReinterpretationLast` still holds.
   - The `runprofile/doc.go` paragraph and the `reinterpret.go` file header are updated.
   - `configreg/doc.go` and `hubreconcile/doc.go` describe reinterpretations generically and list no profile reinterpretations, so nothing goes stale. **Covered.**
7. **Commit messages and departures**
   - Each feature commit carries a `Root-Cause:` trailer naming the code-level defect its diff touches: `missingBaseError`, `countCommitsOriginLacks`, and the profiles module lacking a reinterpretation. `b828c87` has no body, but other commits in the range carry trailers.
   - There is no `Pattern-Departure:` trailer.
   - The `TwoRepository` row moved into a shared closure with its assertions unchanged, so nothing is loosened. **Covered.**
8. **Declared PATTERN changes**: the directive declares none. **Nothing to land.**
9. **Names of the tooling in changed repo docs**: the changed doc comments name lym verbs (`lym config profiles`, `lym fabric clone`), which are this repository's own subject. **Covered.**

**Findings**

1. **NIT, consistency.** `internal/fabriccli/fabric.go:665-666`: the caller's comment still describes `RefuseHubWithoutBolt` as catching only "a hub a killed clone left without its Bolt repository". The diff widens it to the old layout's `_board` hub too, so the comment now understates what the refusal catches. Evidence: `fabric.go:665-668` against `clone.go:163-166` (new doc: "A killed clone leaves a hub so, and so does the old layout").

**Out of lens, for the correctness lens or the handler:** in `hubreconcile/walk.go:272-288`, `ReconcileHubWideAt` runs the profiles follow before `applyReinterpretations`. That follow is `moveBlocks` → `configreg.MoveSettings` over every `<profile>.<second-level>` block, then `FollowTemplate`, at `configsync.go:596-640`. So a flat `profiles.yaml` goes through the follow before `ReinterpretFlatProfiles` sees it. If that follow errors on a flat file, the walk returns early and the new reinterpretation never runs. No test drives the walk with a flat file; I did not settle whether it errors.

Tool calls:
1. grep for reinterpretation-ID readers, the old refusal texts and docs naming "origin lacks" — the context had no callers or docs of the changed messages.
2. Read the `# Reinterpretations` sections of `configreg/doc.go` and `hubreconcile/doc.go`, and grep the fabricengine/gitrepo docs and other Bolt-dir resolvers — to check docs that might enumerate the changed set.
3. grep `CheckLoad`/`SeedOnly` in configsync and hubreconcile — to see what runs on the profiles file before the reinterpretation.
4. Read `configsync.go:570-600` — the follow's start for seed-only modules.
5. Read `configsync.go:600-665` — the `RunSettingsBlocks` follow that precedes the reinterpretation.
6. grep `MoveSettings`'s error returns — to judge whether the follow can abort on a flat file.

I created no throwaway repositories.
