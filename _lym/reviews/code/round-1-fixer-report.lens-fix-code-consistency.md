```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1–F7 fix agrees with its surroundings and covers each finding's set.

**Findings whose set I left unchecked:** none by search. F3's set of command spellings and F7's set of false denials can't be searched for; I judged both from context only.

**1. BLOCKING: the new `Deps.PathsAt` seam is missing from two seam-completeness lists.**
- **Changed text:** `internal/landingshed/deps.go`, field `PathsAt`.
- **`internal/testkit/envkit/envkit.go:257`:** the full test env sets `ChangedPaths` but not `PathsAt`. `TestFullEnv_FillsEverySeam` (`envkit_test.go:69-72`) requires `NilSeams(FullEnv)` to be empty, so it should now fail.
- **`internal/battencli/wire_seams_test.go:117-118`:** the `intentionallyNil` map lists `Landing.ChangedPaths` and `Landing.MergeBase` but not `Landing.PathsAt`. `TestWire_EverySeamFilled` (same file, line 319; failure at line 343) should now fail.
- **Why the gate missed it:** neither package was a gate target, and the guard step ran only the recording-replay tests in `battencli`.
- **Not verified:** I ran neither test.
- **Change:** add `PathsAt` to the envkit Landing deps, and add `"Landing.PathsAt"` to the battencli map, as was done in `loomcli/wiring_seams_test.go`. Then gate `./internal/testkit/envkit` and `./internal/battencli`.

**2. MEDIUM: the package doc still describes the old worktree-based check.**
- **Changed text:** `internal/landingshed/straylymdirs.go`, `strayLymStop`; its twin at `internal/landingshed/doc.go:211-214` was left as it was.
- **Stale text:** it says Finalize "halts a change that adds or changes a path under the _lym or .lym directory" and "A path the task worktree no longer holds needs nothing."
- **Actual behaviour:** the check now halts only on added paths (in the task head's tree and not in the branch point's), whatever the worktree holds. The second sentence is now false, and the new row `SummaryAtTheRootHalts` relies on the opposite.

Tool calls (5 of 6):
- Grep for the `ChangedPaths` seam's sites: my context showed only the constructors and test fakes the fixer had grepped partially.
- Grep for the halt descriptions across docs and `doc.go`: the package doc was not in my context.
- Grep for mentions of the conditional row and `shellguard/doc.go`: not in my context.
- Read `landingshed/doc.go:195-224`: to see the stale paragraph in full.
- Two greps in one message counted as two calls, on `battencli/wire_seams_test.go`, `envkit.go` and their test assertions: neither file's content was in my context.

No throwaway repositories created.
