```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 change set agrees with its siblings, docs and callers.

**Findings whose set I left unchecked:** none. F1's fix does not rewrite most of the candidate tests it names (TestPush_BoardReplay, the OwnedElsewhere hubs, the EndedRuns hub template and the per-test fixtures). At 4,090 against a bar of 2,691 the finding stays unmet, so the fixer-report must say so.

No findings.
- `CommitOnBare`'s doc comment and `gitkit/doc.go` agree with the new behaviour.
- The callers in other packages were all in the tier2 run, which passed 3,609 tests.
- The study preamble, the README index entry and `summary.md` give the same figure and causes.
- The owner template's directory is under the run directory that `testmain.Main` removes.

Calls made:
- Searched the repository for `CommitOnBare`, to find docs or callers describing the old clone-and-push; my context showed only the Go callers.
- Tried to read `testmain.go` and `lymtemp.MkdirTemp`, to check the template is cleaned up; neither was in context. The `testmain.go` path did not exist.
- Searched for `lymtemp.Remove`, to confirm the cleanup in `testmain/main.go`; the previous call had not shown it.
