```yaml
lens: code-affected-set
outcome: reported
```

Task: review the code-affected-set lens. For each change, I listed what reads or describes it and checked that the diff keeps those right.

**Affected set per change**

- **`InstallTentRecordsCommitter` / `TentRecordsCommitter` replaced by `InstallTentHost` / `TentHost`.**
  - Covered: `cmd/lym/main.go:264`, the test at `broadhostgitrequest_linux_test.go`, `fabricengine/doc.go` and `PATTERN-tent-git-writes.md:163`.
  - A grep finds no old name left anywhere in the repository, tests included.
- **`readHead` replaced by `readHeadFacts`.**
  - Covered: its only caller, `readWorktreeFacts`.
  - The comment at `hostgitrequest.go:185` still names "a stage or a records commit". It describes the worktree facts, and the board facts are read in `hostbolt.go`, so the comment is still accurate.
- **New `HostGitOpKind` values, `OnBolt`, and `HostGitResult` Skip/SkipDetail.**
  - Covered: `strandbroker` checkGitRequest, decideGit, gitFacts and runGit; the wire mapping of `GitAnswer` in `request.go`; `TestClient_SpeaksTheBrokerVerbs`; `TestDecide` rows.
- **Wording of the `refuseEmbedded` refusal message and its way forward.**
  - Covered: the `TestDecide` row matches with `wantWay: "remove that repository"`, a prefix of the new text.
  - No other test or doc asserts the old message "the records commit reaches…".
- **Error text of the creel host-git error ("ran no %s").**
  - Covered: a grep finds no assertion of the old "made no records commit" text.
- **Behaviour of `Bolt.Pull` inside a tent (it now records nothing in rec).**
  - Readers: `hubpull.go` runBoardPull, which sets `Grew` from `env.rec.Len()`; `fabriccore/hubpull.go:188` hubMovedOrCurrent; `beamcli/dobbybolt.go`; `adoptcli/caller.go`; `machinecli/cli.go`; `battencli/catchup.go`.
  - Not covered: runBoardPull and hubMovedOrCurrent. See finding 1.
- **Behaviour of `Bolt.PullThenCommitWritten` inside a tent (rec loses replay losses).**
  - Readers: `boardengine/board.go:471-472` AppendReplayLosses(rec.TakeReplayLosses()), ownerset, registrysetter, hubreconcile, hardencli, fabriccli.
  - Partly covered: the replay losses are logged on the host, but the replay-loss lines in the board are no longer appended. This is a stated design decision in the summary and is not filed as a finding here.
- **Behaviour of `Bolt.Commit` inside a tent.**
  - Caller: `boardengine/sync.go:142` commitDirty, under the board write lock. The host takes no lock, so this is covered.
- **Rule documents.**
  - Covered: the `PATTERN-strand-broker` entry in `PATTERN.md` and its background file; `PATTERN-tent-git-writes` background, with the two new sections; `docs/overview.md` strandbroker line; `creelcli/doc.go`; `strandbroker/doc.go`.
  - Not changed and still accurate: the `PATTERN-tent-git-writes` entry in `PATTERN.md`, whose text covers the code store only.
  - The background's "End to end" section (`PATTERN-tent-git-writes.md:215-219`) claims no coverage of the new operations, so it stays accurate.
- **Declared PATTERN changes.** This round's directive declares none, so nothing is checked.
- **Commit messages.** Neither commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. Nothing to judge.

**Findings**

1. MEDIUM, design, `internal/fabricengine/hubpull.go:98` (runBoardPull).
   - Inside a tent, `Bolt.Pull` sends the pull to the host and records nothing in `env.rec`. So `Grew` stays false, and `hubMovedOrCurrent` (`internal/fabriccore/hubpull.go:186-191`) reports the board side as `HubPullUpToDate` even when the host pull moved the board.
   - The diff changed what `Bolt.Pull` writes to rec and left this reader of rec unadjusted.
   - Evidence: `bolt.go:343-344, 355-356`; `hubpull.go:97-100`; `fabriccore/hubpull.go:188`.
   - Fix: have the board-pull answer carry whether the board moved, for example a moved flag or the before and after tips in `HostGitResult`/`GitAnswer`. Then the routed `Bolt.Pull` can report the move, or runBoardPull can set `Grew` from it.

No throwaway repositories were created.

Tool calls:
1. Grep for old symbol names and the `Grew` consumer, plus PATTERN background mentions. My context did not show the repository-wide references or how `Grew` is read.
2. Read `fabriccore/hubpull.go:180-200` and grep docs for records-commit and broker mentions. I needed `hubMovedOrCurrent`'s use of `Grew` and any stale docs.
3. Grep for assertions of the old error and refusal texts, and read the "End to end" section of `PATTERN-tent-git-writes`. I needed to know whether any test or doc asserts the changed messages.
