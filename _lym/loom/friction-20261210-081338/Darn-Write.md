# Fixing the tier-0 purity guard's prefix match

The board entry asked that a tier-0 test referencing `gitexec.RunGit` stop being flagged, since its test spawned no git.
But `pattern/PATTERN-test-speed.md` bars `RunGit` by name in tier-0 files, and `RunGit` spawns git on every call that is not refused first.
The pattern won, so the whole-name fix changes only which token a failure names, not which files fail.
The author's original complaint, a refused `RunGit` call forced into tier 1, still stands.
Relaxing it needs a pattern change and a way to tell a refused call from a spawning one, which the entry did not ask for.
