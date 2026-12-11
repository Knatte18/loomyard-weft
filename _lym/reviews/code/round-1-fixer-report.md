---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed clause \"its start is refused when a write grant reaches such a directory\" was applied, then the self-check showed it wrong twice: \"such a directory\" reads as the whole per-user state directory, of which only the reed launch directory is guarded (internal/shuttleengine/tenter.go:295), and \"reaches\" includes a grant beneath the guarded directory, which is not probed (internal/shuttleengine/doc.go:71-72). The clause now reads \"its start is refused when a write grant covers the directory that holds that state.\""
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed single line runs past 120 characters with no clause boundary to break at, so it is two sentences: line 11 keeps its text, and line 12 reads \"The Rule names the exceptions, each in a bullet below.\" It points at the Rule line, not by position or count, as the finding asks."
---

# Round 1 fixer-report

## Changes

All findings edit `pattern/PATTERN-lym-files.md`.
They form one group, committed together as 4c018833e.
The self-check fix to F1 came after that commit, so it is committed separately as 7c5d9f02d.

- F1: the Machine-wide state paragraph now names the write-grant refusal as what keeps a confined session out of the state, instead of claiming that no grant reaches the per-user lym state directory.
  The clause is split at its independent-clause boundary to stay under the line limit.
  Fixed differently after the self-check; see the frontmatter reason.
- F2: the per-anchor bullet now reads as an obligation on each directory of that kind.
  It names `shuttleengine`'s guarded paths, `pairteardown` and reed's `Down` as the places the obligation is met.
  Each name was checked against `internal/shuttleengine/tenter.go:282,295`, `internal/pairteardown/reedsession.go:117,122` and `internal/reedengine/lifecycle.go:886,973`.
- F3: the positional sentence "The last two bullets below name the exceptions." now points at the Rule line instead.

The change is docs only, so no test was added or red-checked.
`lym loom lint-comments` passed before each commit.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal, LOW: in F1, "such a directory" can be read as the whole per-user state directory. Fixed in 7c5d9f02d.
- fix-code-consistency, MEDIUM: in F1, "reaches" overstates the guard, since a grant beneath the guarded directory is not probed. Fixed in 7c5d9f02d.
- fix-code-consistency, LOW: the "such a directory" antecedent, a duplicate of the fix-proposal LOW. Fixed in 7c5d9f02d.

## Disputed

None.

## Deferred

None.

## Rulings

None.
