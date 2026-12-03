```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round-2 change set (commit a3735cd25 plus the rewritten `_lym/landing/summary.md`).

**MEDIUM: removed filter test (`internal/beamcli/dobbyintake_integration_test.go`) and the new summary bullet "The filter that leaves recorded issues out of the intake listing stays untested"**
- The change set now disagrees with the decision record's `Added after Discussion` entry, which says "This run tests beamcli's unrecordedOpenIssues filter and bugNotes over a board written through boardengine's writer, and moves the dobbyengine intake seam tests onto the real beamcli wiring wherever the seam is not GitHub."
- After the fix, neither the filter test nor any seam-test move is delivered.
- The review's choice B in F1 and F2 causes this, and the record is not the fixer's to edit.
- The summary states both gaps but does not say the record asked for them. The fixer-report should name the unmet record entry explicitly so the parent sees it, rather than reporting two plain "fixed".

I found no stale twin elsewhere:
- `unrecordedIssues` has no remaining reference under `internal/`, `docs/` or `pattern/`.
- The parent's merge-base diff of `dobbyintake.go` printed nothing.
- The `mail-board.md` `List` row no longer claims the board filter is driven.
- The removed hand-written reads leave nothing for the `beamcli` table in `loom-landing.md` to list.
- The test's doc comment and the summary's fixture list both dropped the fold.
- The `no-fake-other-modules.md` index carries no intake detail that needs updating.

Tool calls (no throwaway repositories created):
1. `git grep` excluding `_lym` with pathspec magic, to find leftover references; it failed on the pathspec and returned nothing.
2. `git grep` over `internal`, `docs` and `pattern` plus a grep of the inventory index, because my context did not show repository-wide references.
