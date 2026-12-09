```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's F1 proposal (drop every fast-forward claim for a beam only behind its parent), as carried out in commit 5db906c71 and the `_lym/landing/summary.md` edits.

**Finding 1 — LOW**
- Changed text: `_lym/landing/summary.md:20`, "The beam branch is not fast-forwarded by the verb itself, and a beam only behind its parent still gets a task."
- Summary: the sentence still implies something else fast-forwards the beam branch, which the proposal's own premise denies.
- Evidence:
  - `internal/landingshed/finalize.go:725` passes `NoFastForward: true`.
  - The revised line 12 and line 22 now say the landing writes a merge commit.
  - "Not fast-forwarded by the verb itself" therefore contradicts them for a reader.
  - The review's `fix` did not cover line 20. Its premise (every landing is a merge commit) reaches this line.
- Suggested wording: "The verb itself does not move the beam branch, and a beam only behind its parent still gets a task."

**No other breakage found.** The proposal's deletions leave the surrounding text coherent:
- `doc.go` still says the lookup lands "by a true merge", and line 197 still says Finalize brings the parent in.
- The `mergeParent` doc and the `cli.go` Long help end at "as an ancestor".
- A grep of `internal/beamcli` and `docs/overview.md` finds no remaining fast-forward claim about this landing. The one `overview.md` hit, line 629, is about records and is unrelated.

Throwaway repositories created: none.

Tool calls (1 of 6):
1. `grep -rn -i "fast-forward|fast forward"` over `docs/overview.md` and `internal/beamcli`, to confirm no other claim survived. My context held only the files the fixer read.
