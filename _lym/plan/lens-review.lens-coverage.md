```yaml
lens: coverage
outcome: reported
```

Coverage lens: I checked each decision and acceptance criterion against the cards and their planned tests. Findings:

1. **BLOCKING — D10, "Every other `lym fabric` verb that writes the code store … refuses inside a tent" (card 14).**
   - Card 14's guard lets `commit`, `sync`, `pull` and `push` without path flags through, claiming they write only the records store.
   - `pull` moves the code side: `internal/fabriccli/weft_verbs.go:337` reads "pull warp and weft, reconciling a rebased warp", and lines 348-364 describe it advancing or resetting warp. `Fabric.Pull` (`internal/fabricengine/pull.go:181`) runs that flow.
   - `push` pushes "the warp branch and the weft branch" (`weft_verbs.go:232`, `:394`).
   - So a tented `pull` or `push` would write the code store without being refused. `sync` needs the same check.
   - No row of `TestTentedCodeStoreGuard` covers these verbs.
   - Fix: let only the verbs that touch the records store alone pass, and add rows for `pull` and `push`.

2. **MEDIUM — D10's record check on the conclusion's second parent (cards 6 and 8).**
   - A continue whose recorded `warp_source` is not on the parent branch must refuse, since otherwise a forged second parent lands. That is critical, because it lands wrong code.
   - Only card 6's tier-0 row `TestHostRunRules` reaches this check.
   - Card 8's `TestHostMerge_StepsActOnTheOwnBranchOnly` and card 17 test only the abort's rewritten `warp_start`. No engine-level test runs `HostMergeContinue` after the record's `warp_source` is rewritten to a commit off the parent branch.
   - Without such a test, the wiring of `HostMergeRecordRefusal` into the continue flow goes untested.

3. **MEDIUM — D7's stage, the check after the add (card 7).**
   - D7 refuses and drops the copy "when it then holds a gitlink under those pathspecs", meaning an embedded repository that the `git add` itself turned into a gitlink. D7's Bound names this check as what keeps a stage from reaching an embedded repository's filters, so it is critical.
   - Card 7's test row covers only "a gitlink added under the pathspecs", a gitlink already in the index, which the check before the add catches.
   - No row stages a path holding an untracked nested repository, so nothing tests the check after the add.

4. **LOW — D7: the daemon logs each operation (card 13).**
   - The record says "The daemon logs one line per operation served, naming the caller, the operation and the outcome."
   - Card 13 logs in `lym loom broker-run` (the host runner), not in the daemon. That is a near operand. Either log at the daemon, or state in the plan why the runner stands in for it.

5. **LOW — D7: directories named by "the hub's anchor hash" (cards 1, 5 and 7).**
   - The record names both per-hub directories "by the hub's anchor hash as reed's per-anchor directories are". `reedengine.LaunchScriptDir` hashes the anchor path with `standalonestate.Hash8(anchorPath)`.
   - The cards instead use `Hash8(hubPath)` for both `tenter-git` (`HostGitConfigDir`) and `lym-host` (`OpenHostGit`, `SweepHostStageDirs`).
   - Either hash the hub's anchor, or state why the hub path is that anchor.

6. **LOW — D10: where a tented `MergeTree` puts its private object directory (card 4).**
   - The record says the directory goes "under the session's TMPDIR".
   - Card 4 uses `lymtemp.MkdirTemp`. Per `PATTERN-lym-files`' Temp root section, that creates a run directory beside the session directory, not inside TMPDIR.
   - It still works under the `lym_temp` grant, but it uses a different operand than the record names.

7. **LOW — D7: the reflog mark on each ref move (card 7).**
   - D7 says "Each ref move writes its reflog entry with the broker's mark in its message."
   - Card 7 sets the reason to `lym host run`, but no planned test asserts that the common dir's branch reflog carries the mark.
   - It is not a critical branch, so this is noted only.

8. **LOW — AC "a tented `lym fabric remove` refuses before any git call" (card 14).**
   - The planned row asserts the refusal text and that the refs are unchanged. It does not show that no git ran.
   - The cheap way to show it is to run the row in a directory whose git would fail if invoked.

Everything else has a card and a test:
- **D7:** policy constructor (card 5); hooks and overrides on wrapped git (card 2 test); refusal while the policy is missing or unapproved, the stage, the `commondir` pin, symlinked `index`, compare-and-swap, the remote-refs try-lock, floor, detached HEAD and sweep (card 7 test); lymdirs names (card 1).
- **D10:** both kinds' admission (card 10 `TestDecide`, card 17); merge steps (cards 8 and 17); `webster-reset`'s leased push, refusal over origin-only commits and the `git switch` refusal (cards 12 and 17); in-tent `remove` and `add` refusals (card 14); tented `MergeTree` (card 4).
- **No fetch in a tented parent-tips read (card 15):** the one fetching read is the `true` call in the `beamParentTips` closure (`internal/beamcli/deps.go:212`), which card 15 guards. The calls at lines 181 and 207 pass `false`. This branch has no test, which is acceptable since it loses no data.
- **D3 (card 11):** `TestTentAccount` and `TestInCodeStore`.
- **Review criteria:** the shed guide (card 14), `PATTERN-tent-exits` (card 12), `PATTERN-lym-files` (cards 7 and 16), and `PATTERN-strand-broker` (card 10).

Tool calls:
- I read `internal/beamcli/deps.go` lines 170-220 and grepped `fabriclayout` for the origin record's fields. My context lacked the `ReadParentTips` call sites other than line 212, and the `ParentWorktree` field card 8 relies on.
- I grepped `internal/fabriccli/weft_verbs.go` and `fabricengine`'s `Pull` to check card 14's claim that `pull`, `push` and `sync` write the records store alone. My context lacked their bodies.
