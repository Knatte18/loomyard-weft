---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1, fixed as proposed, commit 5db906c71:
  - `internal/beamcli/doc.go`: deleted the line saying the landing fast-forwards the beam branch.
  - `internal/beamcli/mergeparent.go`: deleted the same claim from the `mergeParent` doc comment.
  - `internal/beamcli/cli.go`: the `Long` help of `mergeParentCmd` now ends the sentence at "as an ancestor.".
  - `_lym/landing/summary.md`: line 12 says the landing still brings the parent in by a true merge commit, as for any merge.
    The light-task line now says its landing, in Finalize under the parent lock, is the one place the beam branch moves,
    and that the landing writes a merge commit, which supersedes the claim in the commit message of 74a7beac6.
  - `_lym/landing/summary.md` line 20, from a self-check finding: "not fast-forwarded by the verb itself" now reads "does not move the beam branch".
    `_lym` holds no commit of mine.
- `lym loom validate-description` answers ok, `lym loom lint-comments` answers ok, and `go build ./internal/beamcli` compiles.
- No test was added or changed, so no red-check applies.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: LOW, `_lym/landing/summary.md:20` still implied a fast-forward; fixed as proposed.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
