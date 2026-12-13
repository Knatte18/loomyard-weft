```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set agrees with its surroundings and covers each finding's whole set.

**Sets left unchecked:** none of the review's finding sets. For F3, I did not read the callers of `pairSessionLive` (finding 3).

**Findings**

1. **LOW.** Changed text: `internal/pairteardown/doc.go:71-72` and the new top-of-function refusals in `EndSession` and `EndForCancel`.
   - Summary: the doc line just above the edit now describes a path that no longer appears reachable.
   - It reads "Inside a tent an open pull request stays open, and a Warn names the operator's close from a host shell."
   - The pull request is closed only by `RemovePair` and `EndForCancel`. `EndForCancel` now refuses inside a tent before `closePR`.
   - `RemovePair` runs only after a successful `EndSession` for the same request, in `Run` and in batten's producer (`battencli/wire.go:1160` then `:1171`). Its own doc comment says those are its only sequencers.
   - So the sentence, and the tented argument at `pullrequest.go:78`, look dead.

2. **LOW.** Changed text: the new refusals in `stopAll`, `start`, `EndSession`, `EndForCancel` and `HubDeps`, against `_lym/landing/summary.md`.
   - Summary: the change description's "**Direct tent checks.** Three callers reach reed's server without building an engine through the new builder" is now incomplete.
   - It lists only `BeamUp`/`BeamDown`, `HubStrands` and `loom run`.
   - This round added direct checks in `beam stop --all`, `beam start`, the pair teardown's session end and cancel, and the prime's refusal in `HubDeps`.

3. **LOW.** Changed text: the rewritten bullet in `pattern/PATTERN-strand-broker.md`, "A caller that reaches reed's server by another path … checks the tent mark itself and refuses the same way."
   - Summary: two direct session listings reach the server with no tent check of their own.
   - They are `pairSessionLive` (`internal/battencli/cancelcmd.go:559-564`) and `otherPairSessions` (`internal/pairteardown/reedsession.go:26-31`). Both call `reedengine.ListSessions`.
   - The sentence's claim was already in the old bullet, so the fix did not introduce it.
   - `otherPairSessions` is wired as the topology's in-flight probe (`teardown.go:734`), and `EndSession`'s new check now precedes its removal probe.
   - Unverified: whether a tented call can reach `pairSessionLive`.

The rest agrees:
- The `reedengine.New` sites outside the seam are each covered by a tent check or switch. For `list`, `watchdog` and `place-window`, the check is reed's pre-run (the refused-verb set, and the tented wiring for `list`).
- `down` is in the refused set, so `lym reed down` ends no process inside a tent.
- `DownWorktree` refuses in `wireLocation` before it ends anything.

**Tool calls**
1. Grepped `reedengine.New`, `EndSessionByName`, `ListSessions` and tent checks, to rerun F3's search; the context held only the review's list.
2. Grepped the docs and patterns for tent and seam statements, to find sibling doc claims not shown in context.
3. Grepped package docs and the `PausePair`/`HoldRun` callers, to check F2's and F4's doc and caller sets.
4. Read `tentedRefusedVerbs` and `list.go`'s direct read, to confirm how `list` and the hidden verbs behave inside a tent.
5. Read the `down` path in `reedcli/up.go`, to check for a teardown that ends processes before it refuses.
6. Read `pairSessionLive` and grepped `otherPairSessions`' users, to check the remaining direct listings.
