```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the affected set of the diff, meaning everything its changes force outside the lines it touches.

**List, per change**

1. **`FieldWarpOwed` / `OwedRead` / `Owed` / `OwedErr` became `FieldWarpAhead` / `WarpAheadRead` / `WarpAhead` / `WarpAheadErr`.**
   - Set: `pullCodeNext`, `pullCodeVerdict`, `pullRead.reader`, `TestPullFlow`.
   - Covered. A repo-wide search finds no leftover `warp_owed` or `FieldWarpOwed`, in Go, markdown or YAML.
2. **`primeAheadByOwedTips` and the inner `aheadByOnly` were removed.**
   - Set: the `pushledger` import in `pull.go`, and the exported `AheadByOnly` with its callers `loomcli/landingparentpush.go:70` and `runpusher/parentseams.go:307`.
   - Covered. `AheadByOnly`'s signature and result are unchanged, and `OwedTips` still has callers.
3. **`s.earlier` is now filled in `readWarpAhead` instead of `readWarpRewrite`.**
   - Set: `readWarpRewrite` and `firstUnreached`.
   - Covered. The rule always asks for `FieldWarpAhead` before `FieldWarpRewrite` and `FieldWarpUnreached`.
4. **An only-ahead branch now reads as level in every pair.**
   - `battencli.PullPrime` and `battenshed` Land: Land with no deploy passes, and with a deploy goes on to `waitLandedOnOrigin`. Covered, except for F1.
   - `actionengine` `levelPrime`: goes on to `TipLanded`. Covered, except for F1.
   - `PullHub` (`pullPairSide`) and the `pull` verb: they report no error and no advance. Covered.
   - `originjudge.go:259` sends only `BranchRewritten` to `lym fabric pull`, and that state is never an only-ahead branch. Covered.
   - `loomshed/aheadcheck.go:379` and `runfsm/act.go:233` use the pull for its fetch and records side. Unaffected.
5. **`ErrWarpDivergedUnpushed` is reached in fewer cases.**
   - Set: `broadsync_test.go:269` (rewrite plus an unpushed commit, still true), `landpull_integration_test.go:37` (origin moved, still true), and the comment at `battenshed/land.go:59` ("a diverged prime included", still true).
   - Covered. No stencil, contract or other document quotes the message.
6. **Prose that describes the pull.**
   - The `Fabric.Pull` doc comment is right and names the rewind exception.
   - `weft_verbs.go:347` and `docs/overview.md:764` leave the exception out (F2).
   - `docs/overview.md:575`, `docs/overview.md:2757`, `battenshed/land.go:104` and `batten-recipe.yaml:34` say only that the prime is pulled. Unaffected.
   - `landingshed/doc.go:67` and `:113` describe the landing's own reads, which still use `ParentAheadByOwed`. They remain true.
7. **PATTERN entries.**
   - No `PATTERN.md` entry or background file I searched states the old rule, and the round declares no PATTERN change.
   - `PATTERN-fabric-core`: the rule stays in the core with tier0 rows, and `FieldWarpAhead` is read once. Its reader also refreshes `WarpUpstream`, which the field's doc comment declares. I do not judge this a violation.
8. **Stencils.** The diff touches none, and none describes this behaviour.
9. **Commit messages.** `Root-Cause:` names the defect the diff removes. `Loosened-Check:` names the row that was removed. There is no `Pattern-Departure:` trailer, and I found none needed.

**Findings**

**F1: LOW, design, `internal/battenshed/primewaits.go:140`**
- **Summary:** An unrecorded local commit in the prime, such as an operator's own, used to be refused at the pull. It now reaches `TipLanded`, whose way forward cannot settle it.
- **What happens:** `PushPrimeTip` only sets `PushNow` on the landing entry. The landing target pushes the code branch only to a tip a landing recorded as owed. A prime HEAD that is no recorded landing is therefore never pushed, and the step waits the whole `PrimeWaitBound`. It then tells the reader to run `lym loom pusher --worktree . --landing --push-now`, which will not push that commit either.
- **Who meets it:** the action runner always, and Land when a deploy is configured for the parent.
- **Evidence:** `internal/fabriccore/pull.go:342`, `internal/actionengine/runner.go:224-233`, `internal/battencli/primeeffects.go` (`PushPrimeTip`), `internal/battenshed/primewaits.go:130-142`, `pattern/PATTERN-pair-remote.md:88`.
- **Fix direction:** have the message also name the case of a prime commit that is no landing, which the operator pushes or moves off the branch.

**F2: NIT, consistency, `internal/fabriccli/weft_verbs.go:347` and `docs/overview.md:764`**
- **Summary:** Both say without exception that a branch only ahead of its upstream is left as it is. A branch origin rewound is also only ahead. A task pair then refuses the pull, and a prime may be reset to origin.
- **Evidence:** `internal/fabriccore/pull.go:342-373`. The `Fabric.Pull` doc comment at `internal/fabricengine/pull.go:179` carries "unless origin rewound it". The help text does name the task-branch rewind in a later bullet, so only the ahead bullet reads wrong on its own.
- **Fix direction:** add "unless origin rewound it" to both sentences.

**Tool calls (2)**
1. A repo-wide search for `ErrWarpDivergedUnpushed`, its message and the old and new field names, plus every document, contract and code line that mentions the prime pull. My context held no search of `contracts/`, or of the error's users by name.
2. `originjudge.go:240-275`, the tests that name the hub or prime pull, the flow list in `fabriccore/doc.go`, and the `AheadByOnly` uses in `fabricengine`. My context showed only one line of `originjudge.go` and none of those tests.

I created no throwaway repository.
