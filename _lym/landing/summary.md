# Keep the farm server's git off tenter's freeze verb

A farm server now runs its git without `lym tenter freeze`, and a stray-file check that cannot list files now warns instead of skipping at Info.

## Why

Since the farm server became lym itself, `internal/gitexec` runs every git child through `lym tenter freeze` while a tenter start is registered under `$XDG_RUNTIME_DIR/tenter`.
The suspected cause, not confirmed, is that the verb cannot run inside the farm server's namespaces, so the git call fails.
`gaterun.UntrackedFiles` logged such a failure at Info and skipped the stray-file check.
`TestFarmWorktreeFlowsOnOneLiveFarm/MatchesLocalAndSeesTheWorktree` failed three times on one machine and passed on another and on a later run of the same branch; neither the registered start nor the verb's failure was observed there.

## What changes

- `gitexec.SkipFreeze` is new.
  After a process calls it, every later git child runs without the freeze verb, whatever start is registered.
  `runFarm` in `cmd/lym/farm.go` calls it first, so every farm mode skips the verb.
  A farm runs git only on its own copies, which no tenter start can write.
- `gaterun.UntrackedFiles` and `gaterun.StrayLine` return an error where they returned a bool or an empty string, and `UntrackedFiles` no longer logs.
- `gaterun.UncheckedLine` renders a one-line warning that the run is not checked for files it leaves, with the cause and a way forward.
  The `gatecli` callers (`runTier`, `runGreenAware`, `rerunAfterFarm`, the budget rerunner) print a failed first listing to stderr, log it at Warn, and put it at the head of the tier's log.
  `gaterun.RunAttempt` logs it at Warn and writes it to its output writer.
  A listing that fails only after the run appends the warning to the end of the log in `runTierChecked`, and `RunAttempt` writes it to its shared output.
  The warning fails no run: the run's outcome stays its own.
- `internal/testkit/tenterkit.RegisterStaleStart` replaces the helper private to `freeze_linux_test.go`, so the farm test can share it.
- `pattern/PATTERN-gitrepo-client-boundary.md` and the `gitexec` and `gaterun` package docs state the new exception and the warning.

## Design decisions

- The skip is process-wide and set once at the start of the farm modes, rather than per call.
  Every git a farm server runs is on its own copies, so no call needs the verb.
- A failed listing warns and does not fail the run.
  A worktree outside any repository is a legitimate case for a tier, so failing on it would break runs that were fine.
  The warning makes the skipped check visible.
- `TestFarmWorktreeFlowsOnOneLiveFarm` now starts the farm servers with a registered stale start over an unrelated temp directory in their `XDG_RUNTIME_DIR`.
  That setup makes the farm server's git go through the freeze verb, as on a machine with a registered start, and the test then checks the worktree's untracked files are still listed.
  It does not show that the verb fails inside the farm namespaces, and no run showed the test failing without `SkipFreeze`.
  Whether the verb was the cause on the failing machine was not observed.
- Tests whose root is no git worktree use `runTierUnlisted` so the new warning stays out of their stderr.

## To check by hand

- Run `TestFarmWorktreeFlowsOnOneLiveFarm` and `TestRun_RunsGitUnderTenterFreezeWhileAStartIsRegistered` on a machine with a real tenter start registered; neither was run for this description.
- No before and after figures exist for the original three failures on neve; confirm the farm test passes there.

## Merge danger

**Door:** two-way
**Blast radius:** farm

The change also reaches `gitexec` (the new `SkipFreeze`), `gaterun` (the changed signatures of `UntrackedFiles` and `StrayLine`, and `RunAttempt`'s output) and `gatecli`.
A wrong skip would run a farm's git unfrozen; a wrong warning would add noise to a tier's log.
