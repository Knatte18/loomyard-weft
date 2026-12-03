---
round: 1
focus:
  - "Plain-worktree gate calls (internal/gatecli/run.go, gateload.go, lymcwd.MainWorktreeRoot): trace every later use of the substituted hub `location` against `plainRoot` (scope forms and flags beside explicit targets, env config, run records, slots, detached and card-fixer paths, other callers of loadGate, -C from inside or outside the hub) and settle whether any of them reads, writes or tests the hub worktree where the plain worktree is meant."
  - "Which directories hubOfRepository accepts: settle what happens for a plain worktree of the records or board repository, a bare or separate-git-dir layout, a submodule, and a hub whose config is absent or broken, and whether each gets the config, tier dirs and refusal text that fit it."
  - "Drift judge guard (internal/driftengine/judgesnapshot.go): settle whether exempting the whole kept ask directory leaves a judge write there able to change what a later reader of the kept copies trusts, and whether _lym/kept/asks has any writer or reader the stated reason does not cover."
  - "resumeJudgeSession (internal/driftengine/verify.go): it now restamps CheckedAt, clears GuardHalt and EndedAt on every resume and runs before askToRepeat, which still receives the earlier `rec`. Follow every reader of those fields and settle whether a change or halt from the earlier attempt can be dropped or misattributed, including across a re-ask, a failed resume and a lost snapshot."
  - "Hub reconcile restore (internal/hubreconcile/walk.go): settle whether an override written beside the walk can still be removed or overwritten on any failure path, including writes between the first snapshot and the second, the paths that fail before the second snapshot, and a file that both the walk and another process wrote; also whether this failure path accounts for what issue #378 observed."
  - "report landed (internal/reportengine): settle whether joinOnly leaves any field ListLanded reads unchanged, whether the real FilesUnderDirAtRevision matches the old recursive listing (relative names, absent directory, non-file entries) and the fake, and what other per-tag or per-landing cost remains on the listing path against the issue's ask to cut its time per call."
  - "Loosened-Check trailers on the drift commit: compare every assertion removed or widened in tests existing at the review base with the trailers and their stated measured cause, in every test file of the range."
  - "Docs and claims: check _lym/landing/summary.md, commit messages and the changed doc comments against the diff, including claims of improvement without figures, whether repository docs or specs that describe these four behaviors still agree with the code, and whether the Merge danger door and one-word blast radius cover all four changes."
---

Seed focus for round 1.
The range holds independent fixes for the board entry's parts, so each part also needs the base check that the diff does what its issue asks.
