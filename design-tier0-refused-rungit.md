# Tier-0 purity guard still forces a refused RunGit call into tier 1

`tier0-refused-rungit` · Note · enhancement, pattern, gate, git

Imported from [issue #429](https://github.com/Knatte18/loomyard/issues/429).

## What happened

Issue #428 asked that the tier-0 purity guard stop flagging a tier-0 test that references `gitexec.RunGit`, since that test's call is refused before git is spawned.
The fix made the guard match banned tokens as whole names, so `RunGit` no longer fails as a substring of `gitexec.Run`.
But `pattern/PATTERN-test-speed.md` bars `RunGit` by name in tier-0 files, because `RunGit` spawns git on every call that is not refused first.
The fix therefore changes only which token a failure names, not which files fail.

## Why it is abnormal

The original complaint still stands: a tier-0 test whose `RunGit` call is refused, and so never spawns git, is still forced into tier 1.
The guard cannot tell a refused call from a spawning one, and #428 is closed with that part unresolved.

## What to do

Decide whether a refused `RunGit` call belongs in tier 0.
If it does, change `pattern/PATTERN-test-speed.md` to allow it,
and give the guard a way to tell a refused call from a spawning one, such as a named refusal seam the guard allows.
If it does not, state the reason in the pattern so the next author does not file #428 again.

Provenance: task `purity-guard-matches-runget`, note `Darn-Write.md`.
