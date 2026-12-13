---
format: 5
approved: true
language: go
---

# Plan: Send a tented session's git writes through a git shim and a typed broker request

A tented session's `git` meets `lym gitshim`, a script in a per-binary shim directory put first on the session's PATH.
The shim passes every call outside the session's code store, and every read, to the real git; refuses a closed list of write forms; and forwards `add`, `commit` and `reset` to creel's daemon as a typed git request, after running the commit hooks inside the tent.
The daemon places the caller, decides the request by D6's rules in `strandbroker.Decide`, and runs it on the pair's own branch through the `fabricengine` host-git verbs `tent-git-host-runs` adds.
`gitexec` and the shim resolve the real git through one resolver that skips every shim directory, and code runs get PATH without the shim.

## Card Index

1 — git-shim-paths — name the shim root in lymdirs and add the per-binary directory and PATH-strip functions in tenting
2 — gitexec-real-git — resolve the real git past every shim directory for every gitexec spawn
3 — gitrepo-update-stage — add gitrepo's update-mode stage into a private index and its unmerged-entry read
4 — fabricengine-host-git-request — read the git request's facts and run it on the own branch, with the update-mode stage and the reflog mark
5 — strandbroker-git-rules — the typed git request and D6's rules in Decide, and `PATTERN-strand-broker`
6 — broker-git-verb — creel's git broker verb, the per-verb after-accept message, the handler's facts and run, `Client.Git`
7 — gitshim-reading — the shim's pure reading of argv into pass, forward or refuse
8 — gitshim-run — the shim's shell, hooks and the hidden `lym gitshim` verb, and `PATTERN-gitrepo-client-boundary`
9 — tenter-shim-grant — the tenter bump, the `git_shim_dir` grant and the shim script written before each tented start
10 — shim-first-on-path — the shim first on a tented session's PATH and in Claude's env file, and off every code run's
11 — tented-git-e2e — the tier-2 end-to-end test and the shim's latency figure

## Shared Decisions

- **What the dependency already holds.** `tent-git-host-runs` adds the own-branch verbs (`HostGit` with `Commit`, `ResetMoving`, `ResetInPlace`, `Stage`), `PairOwnBranch`'s slug-only read, the try-locks `TryHoldPushRound` and `TryHoldRemoteRefs` (the record's "gitrepo method taking the push round lock outside a push"), the host-git policy, and `LYM_CODE_STORE` and `LYM_WORKTREE` in the tent's environment.
  No card here repeats them; card 4 builds the git request on them.
  That plan's "ResetMoving takes its floor from the caller" leaves D6's floor to this part, so card 4 gives `ResetMoving` a reader of it, which it calls under its two locks.
- **The daemon runs the operation.** Unlike the gated kinds, which a detached runner runs, the git verb is short enough to answer in the exchange (D5), so the daemon's handler reads the facts, decides and runs, and writes the one log line per operation itself (card 6).
  It stops reflog creation for its own git once at its start, per `tent-git-host-runs`' added entry "Host git writes no reflog and follows no planted link"; git still appends to a branch reflog that exists, which is where D6's trusted reflog lives, each host ref move's entry opening with `HostReflogMark` (card 4).
- **One fact type.** The handler fills `strandbroker.Facts.Git` with `fabricengine.HostGitFacts`, so `Decide` stays pure over a plain struct and fabric reads every git fact through typed `gitrepo` methods and `dotgit` (`PATTERN-fabric-boundary`, `PATTERN-gitrepo-client-boundary`).
- **The embedded-repository refusal sits before the add.** A nested repository's clean filter can run during an outer add (D6's probes), so the refusal is `Decide`'s, from facts that run no filter; the host's checks of the index copy after the add stay as the dependency built them.
  The criterion's stage rows are held in two halves: card 4's tier1 test shows each stage form's fact read lists the embedded repository or gitlink with no filter run, and `TestDecide` (card 5) refuses every stage whose `Embedded` facts are non-empty.
- **The caller and the request are checked before the host git opens.** `strandbroker`'s pure `gitCallerScope` (card 5) refuses a caller `Decide` would not scope, any caller placed in the prime included, and its pure `checkGitRequest` refuses a malformed body, op or pathspec, git's `:` magic included.
  The handler (card 6) runs both before it opens a `HostGit`, so neither a refused caller nor a hand-made request reaches a host read.
- **Shim paths live in tenting.** `lymdirs` is stdlib-free, so it holds only `GitShimDirName`; the root, the per-binary directory (`Hash8` of the binary's path, as reed's per-anchor directories are named), the strip and the script writer live in `internal/tenting`, which `gitexec`, `shuttleengine` and the shim already reach (card 1, card 9).
- **The grant waits on tenter.** Per the decision record's added entry "The shim grant comes through tenter's lym-agent test data", card 9 bumps `go.mod` to the tenter tag the parent records, and the mirror test stays exact.
  Card 9 sits after the shim's own cards and before the PATH card, since a shim first on PATH with no exec grant would break every session's git.
- **The shim's script is keyed by the lym binary that runs tenter.** `tentConfinement`'s `tenterPath` is that binary, so the script execs the lym that started the session (D1).
- **Test placement.** The tier0 cores carry the rule corners (`TestRead`, `TestDecide`, `TestRealGit_SkipsEveryShimDirectory`, `TestGitShimDirs`); real git and tenter run only in the tier1 host and shim tests and the one tier2 end-to-end test (`PATTERN-test-speed`).
- **Tier0 budget.** The new and widened tier0 tests add about 1.0 second to one tier0 run: card 1 0.1, card 2 0.1, card 5 0.1, card 6 0.1, card 7 0.2, card 8 0.1, card 9 0.1, card 10 0.2; within the plan's 60 seconds.

## PATTERN changes

- `PATTERN-gitrepo-client-boundary` — changes: Running git or writing remote-tracking refs: via gitexec/gitrepo, raw if pinned; lym hooks only, no repo programs (tent shim: agent git, hooks in-tent), freeze while a `git_check` start runs; fabric parses no git output, gitrepo/dotgit do; fetch/pull/push under remote-refs lock. (test)
- `PATTERN-strand-broker` — changes: No request carries a key, a command line, an argv or an environment, or caller text bar what its kind states: fabric-merge's step and merge-stage's paths, and the git request's commit message and pathspecs, checked against facts read on the host. None starts an orchestrator. (test)
