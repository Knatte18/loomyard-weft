---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed `sender.Name != target.Name` guard also let a tented process type free text into its own strand's untented session. Only a command into one's own session is exempt now."
  - id: F2
    disposition: fixed-differently
    reason: "The reply refusals moved into one helper that both `relayReplyCheck` and `ReplyWith` call, instead of being worded twice. The proposed test row, a body past the limit, counts nothing even without the fix, so the row uses a body within it."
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

# Fixer report, code round 1

## What changed

- **F1** `inject` and `Forward` refuse a tented sender's send to an untented strand.
  Fixed differently: the proposed guard was `sender.Name != target.Name`.
  A process lym runs inside tenter from an untented session bears that session's strand name,
  so the guard would have let it inject text there.
  The check now skips only a command into the sender's own session.
  The unverified helper is `strand(orch)`, which exists in `verbs_test.go`.
  `PATTERN-agent-addressing`, `docs/overview.md`, the package doc and the change description say the same.
- **F2** A send that is refused or fails unstored gives its bytes back (`refundSlackBudget`).
  A reply to mail the sender cannot answer is refused before anything is counted (`repliedMessageLocked`).
  The refund on a failed journal append in the two cross-machine paths has no test, since no seam fails the append.
- **F3** A run-record lookup that fails is logged at Warn and the revival goes on; only a failed write aborts it.
- **F4** `alertDestination` returns early when its cursor lies past the bytes read.
  No test: the shrink is a race between two reads, and the finding is no coverage gap.
- **F5** The test is now the table `TestHubTenting_ReadsTheOrchsLaunchRecord`.
  The unverified key is `run_dir` (`orchengine/state.go`); the fixture writes the state through `orchengine.SaveState`.
- **F6, F7** `docs/overview.md` as proposed; the hook's behaviour matches `slackcli/hook.go`.
- **F8** Blast radius is `hub`; `lym loom validate-description` passes.
- **F9** Comment as proposed, wrapped over two lines for the line-length lint.
- **F10** The failure messages name `reviveRecordingTented`.

The last gate run over `internal/creelengine`, `internal/creelcli`, `internal/shuttleengine` and `internal/dobbyengine`
passed (tier0, 3631 passed, 0 failed, 10 skipped).

A last, empty commit carries the `Loosened-Check` line for `TestStore_TentedSenderMail`,
whose journal count now filters on the receiver alone.

### Red checks

Each failed with its code broken and the code was restored; the tree was clean afterwards.

- `TestStore_TentedSenderMail`: the orch inject and forward rows were delivered with their checks removed.
  The own-session text row was delivered under the `sender.Name != target.Name` guard.
  The remote-control row was refused with the check made unconditional.
- `TestStore_TentedSlackBudget/ARefusedSendSpendsNothing`: all rows hit a budget refusal on the later post.
  The refunds of `post` and `ReplyWith` were removed, and for the non-holder row the early reply refusal too.
- `TestRevivalLine/SwitchOffRevivesBesideAnUnreadableRunRecord`: the revival failed with the lookup error returned.
- `TestHubTenting_ReadsTheOrchsLaunchRecord`: the tented row read false with `orchTented` answering false.

## Self-check

- fix-proposal, MEDIUM, own-session exemption of inject covers free text: fixed as proposed.
- fix-code-consistency, LOW, the change description's test list was stale: fixed.
- fix-code-correctness: no findings.

## Noticed, not fixed

All three forks named this as outside their scope, and no review finding covers it.
A tented sender's `Forward` to `<shortname>:SLACK` passes the tented check and spends no Slack budget,
so a body one tented strand posts to another and has forwarded there would be uncounted.
Whether the relay posts such forwarded mail was not checked.

## Disputed

None.

## Deferred

None.

## Rulings

None.
