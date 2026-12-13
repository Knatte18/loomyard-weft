---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The hooks path is not read with rev-parse --git-path hooks through gitexec: confinedArgs (internal/gitexec/confine.go) puts -c core.hooksPath=<lym's hooks dir> on every git but git config, so that read would name lym's directory and no repository hook would run. The card reads config --type=path --get core.hooksPath instead. The reads also pass the call's GIT_DIR and GIT_WORK_TREE as extraEnv rather than nil, since childEnv (internal/gitexec/gitexec.go) drops both and routing depends on them."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "--exec-path with no value is not refused: git prints the exec path and runs no subcommand, so the call passes. --exec-path=<path> is refused as proposed."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed-differently
    reason: "A hand-made Client.Git request is not the only input that reaches the refusal: a shim call with GIT_ALTERNATE_OBJECT_DIRECTORIES set resolves a commit the code store lacks, since the shim refuses no such variable and gitexec keeps it. The card names both."
  - id: F13
    disposition: fixed
---

## What changed

`lym loom insert-card` added card 3 (`gitrepo-update-stage`), so the review's cards 3 to 10 are now cards 4 to 11.
The numbers below are the new ones.
`lym loom validate-plan` passes, with only `create-new-unit` informational findings.

- F1: card 8 gives `gitshim` the skip-stencil-seed annotation, adds the row to `TestSkipStencilSeed_HonoursTheAnnotation` and states what the rest of the root pre-run does.
- F2: card 8 reads through `gitexec.RunWithEnv`, gains `hooksDir`, keeps raw only the pass-through exec and the hook runs, and adds test rows for `core.hooksPath` and `GIT_DIR`.
  Card 7's `Alias` and `IsCommit` lookups now take the effective directory, which the gitexec calls need.
- F3: card 4 moves `ResetMoving` and `ResetMoveOptions` to Edit, adds `ReadFloor` and `hostGitFloor`, and sharpens the advanced-tracking-ref test row.
- F4: card 4 moves `HostGit.Stage` to Edit, with one body shared with `StageUpdate`.
- F5: card 2 resolves `RealGit` in `runAttempt` and leaves `gitCommandLine` unchanged.
- F6 and F13: card 5 adds `gitCallerScope` and `checkBrokerPeer`, card 6 runs the scope and request checks before `gitFacts`, and the overview's shared decision says so.
- F7: card 7 lists git's global options and their handling, with two `TestRead` rows.
- F8: new card 3 holds the two `gitrepo` methods; card 4 uses them and runs after it.
- F9: cards 5, 6, 8, 9 and 10 edit `docs/overview.md`.
  This covers the broker verb lists the review did not name.
- F10: card 6 says the reflog switch covers the daemon's event-record commits and accepts that effect.
- F11: card 5 tests in-progress ahead of HEAD.
  A rebase now names only the host shell, since `git reset --hard` leaves a rebase in progress.
- F12: card 5 names the inputs that reach the non-commit-target refusal.

## Self-check

- fix-consistency, LOW, card 2's "every spawn" sentences against the wrapped run: fixed.
- fix-consistency, LOW, card 8 states no tier0 figure: fixed.
- fix-consistency, LOW, card 4's "which" reads as `hostGitFloor` taking the locks: fixed.
- fix-proposal, LOW, F12's reachability claim is false: fixed differently, as F12's disposition says.
- fix-claims, LOW, `--shallow-file` has no `=` form: fixed.
- fix-affected-set, LOW, `docs/overview.md`'s tenting tree line and tented-start passage stay incomplete: fixed in cards 9 and 10.

## Disputed

None.

## Deferred

None.

## Rulings

None.
