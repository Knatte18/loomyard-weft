---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The doc names the setup difference, as proposed, in shorter sentences. The fix key said to keep line 26, but its subject `It` no longer pointed at the host once line 25 was split, so it now reads `The host now starts tenter once`."
  - id: F3
    disposition: fixed-differently
    reason: "The proposed first bullet listed the tip's tree among the plain git runs. `gitrepo.Repo.CommitTree` reads it in process with go-git (internal/gitrepo/merge.go:321-332), so the bullet names commit-tree, the ref move and the commit line alone."
  - id: F4
    disposition: fixed
---

## Changes

- F1 (commit 6ee96acf4): `internal/gitshim/doc.go` says the host figures came from another setup and do not compare with the 201 ms.
- F4 (commit ae8aced71): `logGitServed` in `internal/strandbroker/handler.go` adds a `stderr` attribute when a served git operation exits non-zero.
  The commit subject also names F3, whose change shares `_lym/landing/summary.md` with F4 and is not in the commit.
- F3 and F4, in `_lym/landing/summary.md` (not committed by this round): three bullets under "Candidates not taken",
  the admission-before-policy order and the lost `git: ` prefix under "The policy check moves",
  and, from the self-check, a "What changes" bullet for the served-log line.

No test was added or changed.

`lym gate test --guards ./internal/gitshim ./internal/strandbroker` passed with no failures.
`lym loom lint-comments` against the merge base passed before the commits,
and `lym loom validate-description` passed after the last edit of the description.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: fixed. The "What changes" list now names the served-log `stderr`.
- fix-proposal, MEDIUM: fixed. The "One git process for the commit" bullet no longer lists the tip's tree as a plain git run.

## Disputed

None.

## Deferred

None.

## Rulings

None.
