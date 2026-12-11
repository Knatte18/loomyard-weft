```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change the diff makes, find everything that calls, reads, asserts or documents it, and check whether the diff leaves any of it wrong.

**Per change, the affected set and whether it is covered**

1. **`judgeDescribable` and `judgePullRequestVerb` removed, `judgeBeamHere` and `judgeAwaitingBeam` added (land.go:583-611, describe.go, pr.go).**
   - Callers: `describe`, `rewriteDescription` (describe.go:27, :50), `prOpen`, `prUpdate` and `prClose` (pr.go) all moved to `judgeAwaitingBeam`. Covered.
   - Indirect caller: the dobby's `rewriteDescription` call at dobbyagents.go:173 now also gets the owner check. That fits PATTERN-owner-machine, and the summary names the rewrite. Covered.
   - A search of internal, docs and cmd finds no remaining reference to either removed helper. Covered.
   - The pull request verbs keep the same order as before: entry, owners, awaiting run, not ready. Their wording is unchanged, since the bodies are the same `judgeLandEntry`, `judgeLandOwners`, `judgeAwaitingRun` and `judgeNotReady` calls. Covered.
   - The `describe` refusals gain the owner check between the entry check and the run check. The doc comment at describe.go:22-26, doc.go:109, cli.go:245 and a new describe_test row (describe_test.go:138-145) cover it.

2. **`markReady` now runs the owner check before reading the ready flag (land.go:186-188).**
   - The doc comment at land.go:184, doc.go:75 and cli.go:842-843 ("flagged or not") all describe the new order.
   - A new TestMarkReady row covers it (land_test.go:472-479).
   - `FlaggedBeamWritesNothingAndStillCommitsWithNoJudgingSeam` strips seams, but `Machine`, `ReadOwners` and `ParentOf` are kept, and a nil `Identity` falls back to the name (land.go:614-618). The row still holds. Covered.

3. **`mergeParent` gains the owner, Beam-Await and not-ready checks (mergeparent.go:35-39).**
   - Doc comment mergeparent.go:22-27, doc.go:195-197 and the cli.go:294-301 help cover it.
   - TestMergeParent gains three rows, and its filing rows start from an unflagged beam (mergeparent_test.go:132, :195). `longBeam` has no ready entry, so it reads false from a missing map key; the row adds the Beam-Await run it now needs (:123). Covered.
   - Every way forward that names `lym beam merge-parent` is reached only where merge-parent would now pass:
     - `judgeParentMerged` (land.go:388) and `judgeRecordedPullRequest` (land.go:492) are reached only from `judgeReadyLanding`, which runs only when the beam is not flagged (land.go:194-198) and after `judgeAwaitingRun` (:233).
     - `judgeOpenable` (pr.go:227) runs only after `judgeAwaitingBeam` in `prOpen` and `prUpdate`.
     - The cli.go:94 and :846 help lines describe those same paths.

     Covered.
   - Outside the package:
     - contracts/orchrole/role-beams.md:36-37 and :73 send the orch to merge-parent only before `ready`, at a drained beam that waits at Beam-Await.
     - internal/reedengine/template_posix.yaml:53-55 has a "merge-in" button that runs the verb unconditionally; after the flag the verb now refuses with its way forward, and no text claims otherwise.
     - docs/overview.md:977 lists no merge-parent refusals.
     - The loom-rubric-code-review.md stencil only names the verb.

     No stale wording. Covered.

4. **Repository rules, declared PATTERN changes and commit messages.**
   - PATTERN-owner-machine (pattern/PATTERN-owner-machine.md) asks for owner checks through `boardengine.OwnedElsewhere`, which `judgeLandOwners` already uses. Consistent.
   - PATTERN-refusal-way-forward: the new refusals reuse existing messages that each name a way forward, and the tests are table rows, not one test per refusal. Consistent.
   - The directive declares no PATTERN changes, so nothing has to land.
   - The commit message carries a `Root-Cause:` trailer naming the missing guard calls, which the diff adds. It has no `Pattern-Departure:` or `Loosened-Check:` trailers. The mergeparent_test fixture change (ready false) loosens no assertion.

     Covered.

**Findings**

None. Nothing in the affected set of any change is left wrong.

**Throwaway repositories**

None created.

**Tool calls**

1. Searched the repository for files naming `beam merge-parent` and read the PATTERN-owner-machine headers. My context had no docs, stencils or templates from outside beamcli.
2. Read the merge-parent mentions in role-beams.md and overview.md, and the start of PATTERN-owner-machine.md. My context did not hold that text.
3. Read the reed beam buttons in template_posix.yaml and the landing and drained sections of role-beams.md, to judge whether the new refusals make their wording wrong.
4. Searched for callers of `judgeRecordedPullRequest`, `judgeParentMerged` and `judgeOpenable`, and for merge-parent in dobbyengine, landingshed and battencli. This confirms every merge-parent way forward is reached only where the verb now passes.
