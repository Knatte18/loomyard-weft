```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covers every member of each finding's set (builder-call sites, destroy.go-only claims, reflog-expiry claims, mutating result types, fabriccore/Snapshot callers).

Findings:

1. **LOW** — `_lym/plan/05-bolt-squash-verb.md`, step 6 and `**Edit:**`.
   - **Summary:** Card 5 appends `fabriclayout.KindRemoteBranchUpdated` for the board's leased push, but the kind's doc comment would then be false.
   - **Evidence:** `internal/fabriclayout/mutation.go:33-36` says the kind "records a leased push once it observably moved a task branch on the remote". The board branch is not a task branch. No card edits `internal/fabriclayout#KindRemoteBranchUpdated`. The `AppendRef` precedent at `internal/fabricengine/handover.go:116` is a task branch.
   - **Fix:** add `internal/fabriclayout#KindRemoteBranchUpdated` under card 5's **Edit:** with one doc sentence naming the board branch.

2. **No finding on the set premises I checked.**
   - **F1:** the cap counts call sites into `hubforge` and `gitkit` over `internal/fabricengine`'s test files (`internal/testkit/scankit/buildercalls.go:79-99`).
     - Only `internal/fabricengine` and `internal/loomcli` carry a cap.
     - `loomcli` is untouched.
     - Cards 4 and 8 reuse existing helpers and `os.WriteFile`, so they add no site.
     - Card 5 owns the new sites, including `gitkit.FixtureGitEnv` in `commitFileAt`, and the cap sentence covers them.
   - **F4:** the destroy.go-only claims are `PATTERN-fabric-core.md:45`, `PATTERN-fabric-boundary.md:36` and `PATTERN-fabric-boundary.md:98`.
     - Card 9 now edits all three files, so every live claim is covered.
     - The remaining hits are under `docs/research`, which is historical.
   - **F6:**
     - `internal/fabricengine/housekeeping.go:8` is covered by card 4, which rewrites that header.
     - `PATTERN-fabric-boundary.md:160` is covered by card 9.
     - `PATTERN-pair-remote.md:70` concerns the code branch's reflog, not the Bolt's, so it is unaffected.
   - **F3:** `destructiveGuardMutatingResultTypes` is a table the guard verifies row by row (`cmd/lym/destructiveguard_test.go:276-296`), and card 5 adds its row.
   - **ChainCommit literals:** the keyed literals at `internal/gitrepo/firstparentreads.go:67`, `internal/fabriccore/boltrealign_test.go:34` and `internal/fabriccore/boltsquashday_test.go:21` stay valid with two new fields. `landingchain.go:85` is a different type.

Not checked: the other `fabricengine` pattern docs and the `export_test.go` header, because nothing in the review's sets pointed there.

Throwaway repositories created: none.

Tool calls:
1. Grepped `pattern/`, `PATTERN.md`, `doc.go`, `housekeeping.go` and `docs/` for destroy.go-only and reflog claims, the builder scan and `ChainCommit{` literals. My context lacked those sites.
2. Read `scankit/buildercalls.go` to see what the cap counts. My context lacked the scanner.
3. Grepped for other builder caps and for the allowlist and mutating-result tables, to confirm which packages carry a cap and how the guard checks the table. My context lacked that.
