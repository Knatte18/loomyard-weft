---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Fixer report, round 1

## Commits

- `c4a934ca7`: F1, F2, F3, F4, F6, F7, F8, F9, F10 (one group, their changes share files).
- `94dccc00d`: F5.
- `df3de47df`, `04856d786`, `de412762b`, `9bf42d1d3`: the self-check's findings.

## What changed

- **F1.** `recordingBroker` is gone.
  `requestFor` in `internal/gitshim/run.go` builds each operation's request, and the request rows assert against it.
  It takes the commit message as an argument, since F3 needs the message read before the stage.
  Rows that reach no broker run `gitshim.Run` with a dial that fails the test.
  The failing dials take their error from `creelcli.GitBroker(nil)`.
  The order of `commit -a` (stage before hooks) is held in the smoke test.
  The two other tests get the shim script from `tenting.EnsureGitShimDir`.
  The unverified point holds: `tmuxkit.Main` sets `XDG_STATE_HOME` to the run's temp directory and clears `LYM_STATE_HOME`.
- **F2.** `tenting.Confinement.PathPrefix` renders as `'PATH=<shim dir>':"$PATH"`, and `Unwrap` reads past it.
  A session gets the prefix, and a code run still gets a literal `PATH`.
  Read for the unverified point: session starts and revivals go through `lineInTenter`, which renders with `Line`.
  The `Argv` callers are probes, a code run's deploy and `claudecli`'s agent start, which had no shim `PATH` before.
  A pane `PATH` that already holds another shim directory keeps it, behind the new one.
  The pane-line functions moved to `internal/tenting/paneline.go`, because the file-length guard failed on `tenting.go`.
- **F3.** `commit -a` checks for an unfinished operation and a detached HEAD, and reads its message, before the stage.
  `fabricengine.ReadUnfinishedOperations` and `strandbroker.RefuseUnfinishedOperation` are now exported,
  so the shim's refusal is the broker's own.
  A HEAD on another branch is still refused only by the broker, after the stage.
- **F4.** `ENOTDIR` reads as no hook.
- **F5.** `role-beams.md` says how to get the archive tag, and that a tented run's push and fetch go to a host shell.
  The driver guide says a tented driver escalates both branch deletes.
  An archive tag this machine creates lands in the common git dir (`keepArchiveTag`);
  the text depends on `rev-parse`, so a tag made elsewhere is covered.
- **F6.** `stage` reads as `add`.
- **F7.** `Operation.Quiet` drops the host's standard output.
- **F8.** `-t` and `--track` are refused.
- **F9.** A true `GIT_*_PATHSPECS` variable refuses a forwarded `add`.
- **F10.** A directory that vanishes during the walk is skipped. No test: the race has no seam.

## Verification

- `lym gate test --guards` over the changed packages: passed.
- Tier1 over the changed Go packages: passed.
- The smoke test `TestSmokeTentedGitReachesTheHostThroughTheShim` (tier2): passed on this machine,
  on the tree of `c4a934ca7`.
  The later commits change only the empty-message stop of `commit -a`, comments, docs and a test row name.

## Red checks

Each was run with the covered code broken, failed, and was restored.

- `TestRead`: the `Stage`, `CheckoutTrack`, `SwitchTrack`, `PathspecVariable`, `PathspecVariableOff` rows
  and the four `-q` rows returned the wrong kind, refusal or `Quiet` value.
- `TestRun_RunsTheHooksAndForwardsOrPasses`:
  `HooksTurnedOff` returned status 1;
  the three merge, detached and missing-file `CommitAll` rows and the empty-message row dialed the broker;
  the request rows returned a wrong request or status with `requestFor`'s switch disabled;
  `RefusedBranchDelete` passed to git with the branch refusal off;
  `FailingDial` had an empty standard error with the dial's error unprinted.
- `TestRevivalLine/AStoredPathPrefixIsNotStacked`: the stored line was wrapped a second time.
- `TestTentAccount`: the session and revival rows failed with no prefix, and the code run row with no stripping.
- `TestRunner_StartsSessionsInTenter`: its tented lines failed with no prefix.
- `TestRealGit_SkipsEveryShimDirectory`: the moved and missing state home rows answered the shim.
- Smoke: `ACommitAllsStageReachesItsPreCommitHook` failed with the stage sent after the commit,
  and `ACommitMsgHooksTextLands` with `-q` ignored.

## Self-check

- fix-code-correctness, LOW, `readCommitAhead`'s comment claimed more than the code: fixed.
- fix-code-consistency, LOW, the beam-ready `fetch` of a one-repository hub was left without the host-shell note: fixed.
- fix-code-consistency, LOW, an empty message still staged under `commit -a`: fixed.
  A hook can no longer fill an empty `-m` of a `commit -a`, since the shim aborts before the hooks run.
- fix-code-consistency, LOW, `readBranchSwitch`'s comment did not hold for git's branch guessing: fixed, comment narrowed.
- fix-code-consistency, LOW, a `TestTentAccount` row name and comment described the old PATH mechanism: fixed.
- fix-proposal: no findings.

The consistency fork also noted, outside its findings, that some Go way-forward messages name `git branch -D`,
`fetch` or `push` (in `adoptcli`, `prreview` and `battencli`).
Neither it nor I checked whether a tented agent can receive them.

## Disputed

None.

## Deferred

None.

## Rulings

None.
