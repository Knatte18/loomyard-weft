---
dispositions:
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
---

# Fixer report, plan round 2

`lym loom validate-plan` answers `ok` with informational findings only.

## What changed

**F14.** Confirmed in `internal/standalonestate/standalonestate.go`: the state root comes from the calling process's `LYM_STATE_HOME`, `XDG_STATE_HOME` or `HOME`.

- Card 1 adds `GitShimScriptHeader`, and replaces `UnderGitShimRoot` with `IsGitShimDir(dir, root)`, which holds both the root test and the header test.
  `StripGitShimDirs` uses it, so a code run's PATH also loses a shim written under another state home; the review asked for the header test in `RealGit` only.
  `TestGitShimDirs` gains that row.
- Card 2 skips by `IsGitShimDir`, and `TestRealGit_SkipsEveryShimDirectory` gains the moved and unset state-home rows.
- Card 9 opens the script with the constant.
- Cards 8 and 10, the card 2 commit line and the overview's card index say "shim directory" where they said "outside the shim root".

**F15.** Confirmed by running the lookup inside this repository's git directory: it prints the common dir, then exits 128.

- Card 8's `Repo` returns an error only for a failure that is no `*gitexec.GitError`.
- Card 7 passes a call with an empty `CommonDir` and refuses a forwarded call with an empty `Toplevel`.
  It also passes every call with `CodeStore` unset before any lookup, so a call with a stripped environment runs no lookup that could fail.
- `TestRead` and `TestRun_RunsTheHooksAndForwardsOrPasses` gain the proposed rows, plus one `update-ref` run from the store's git directory, which holds the first-line parse.

## Self-check

- fix-consistency, fix-proposal (LOW), fix-claims (MEDIUM): `RealPath` read as applying to the relative `Prefix`. Fixed: cards 7 and 8 name `CommonDir` and `Toplevel` only.
- fix-claims (MEDIUM): a `.` PATH entry makes `exec.LookPath` search all of PATH. Fixed: card 2 skips every entry that is not absolute.
- fix-affected-set (LOW), also noted by fix-consistency outside its lens: card 9's in-tent fallback to the shim root does not exist under a moved state home.
  Fixed: card 9 fills the directory `LYM_GIT_SHIM_DIR` names before falling back to the root, and `TestForAgent_FillsTheGitShimDir` covers it.

## Disputed

None.

## Deferred

None.

## Rulings

None.
