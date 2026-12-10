---
dispositions:
  - id: F1
    disposition: fixed
---

# Round 2 fixer-report

## Changes

- **F1** (fixed, commit 43a0c2de7 `gitexec: fix F1 — state that a closed area neither installs nor runs the post-checkout hook`).
  The premise holds: `hostInputs` in `internal/areacli/geometry.go:351` lists `p.stateDir` only as a host input that no write grant may reach, and nothing grants `lymdirs.GitHooksDirName`.
  `runHookInstall` (`internal/fabricengine/runners.go:307`) logs a warning and returns nil.
  - `internal/gitexec/doc.go`, `# Repository config`: after "It holds lym's post-checkout hook alone." the proposed bound is added.
    It is worded as three sentences, because the comment linter refused the proposed single line broken at ", so" as a wrapped break.
    The content is the same as proposed.
  - `pattern/PATTERN-gitrepo-client-boundary.md`, first bullet of `## Repository programs`: the proposed line is added, split at ", so" to stay under the line-length limit.
  - No area grant is added, and the warning in `runHookInstall` is left as it is, per the ruling.
  - Gate: `lym gate test ./internal/gitexec`, tier0, 37 passed, 0 failed. `lym loom lint-comments` ok.
  - No test was added or changed, so nothing needed a red-check.
- **Self-check follow-up:** `_lym/landing/summary.md` Design decisions now says lym's hook runs on every checkout lym makes except inside a closed area, where the hook is neither installed nor run.
  `lym loom validate-description` is ok. The file is under `_lym`, so it is left uncommitted for the loop.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: `summary.md:47` says the hook runs in every repository, which contradicts the new closed-area bound. Fixed as proposed (see Changes).
- fix-proposal, LOW (unverified): inside an area, git may print an `advice.ignoredHook` hint on each hook lookup. Disputed, `premise false`.
  The fix-check rubric (`_bolt/_lym/stencils/burler/burler-fix-check-rubric.md:22`) says a further improvement the review never asked for, which the fix did not make worse, is not a finding.
  The added text adds a documented bound and changes no behaviour, and the fork itself observed no hint.

## Disputed

None of the review's findings.

## Deferred

None.

## Rulings

No parent ruling reached this round.
F1 carries the round-1 F4 ruling, option (a), and that ruling is carried out by the F1 change above.
