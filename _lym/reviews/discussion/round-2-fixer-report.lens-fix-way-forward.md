```yaml
lens: fix-way-forward
outcome: reported
```

Lens: fix-way-forward. I checked that each refusal, wait, step and test row the fix added can be reached and leads somewhere.

**[MEDIUM] D9 and D1: a timed-out child has no way forward, and it can leave the server and anchor waiting forever**
- Changed text, D9: "Past it the request stops waiting and the item shows the action as timed out". D1: "a child that hangs holds the exit and the re-exec until the run's `EndSubject`, the hub's teardown or the operator ends it". D9: "The move therefore waits ... until the hub owner holds no live `view-action` record."
- The item marked timed out names no step to end the child. No view action ends it, and no verb is named for the operator.
- For a child in the prime (`HubOwner`), the only ways the text names are the hub's teardown or an unnamed step.
- Meanwhile the hung child holds the re-exec and the idle exit with no bound. `lym fabric anchor`'s new wait for the prime polls until no `view-action` record is live, and that loop has no bound either (`internal/fabriccli/anchor.go:446-456`: `for { busy ... deps.Sleep(ctx, anchorPassPoll) }`).
- Result: one hung view child stalls the server's deploy, its idle exit and the prime's anchor move, and nothing tells the operator how to clear it.
- Evidence: the anchor loop excerpt above. D9 names no end verb or button for a `view-action` record. Ending one record would need `runproc.EndRecord` (`internal/runproc/end.go:86`), which no step names.
- Needed: the timed-out item, and anchor's "waiting for" note, name how to end the child, for example a view action that runs `runproc.EndRecord` on its record, or a named verb.

**[MEDIUM] D9: after a timeout the child's outcome is lost, and the item invites a second run**
- Changed text, D9: "the item shows the action as timed out, while the child runs on ... and a goroutine of the server goes on waiting on it". D1: "so no child outlives the goroutine that waits on it".
- The waiting goroutine has no request left to answer, and nothing says where a late refusal shows. The item stays "timed out" until its source record changes, which a refused verb never changes.
- Meanwhile the action stays clickable. A second click on a non-idempotent verb such as `lym loom decision add --by operator` while the first child still runs makes two writes.
- Evidence: D9's existing "an inbox item leaves only when its source record changes" and "its refusal answers 422 and is shown under the item", which only a waiting request can do.
- Needed: keep the late outcome on the item, shown on the next refresh, and disable the item's action while its `view-action` record is live.

**[MEDIUM] D3: a recorded hub that fails the new prime resolve vanishes with no cause**
- Changed text, D3: "a recorded or handed path no prime resolves from fails the check and is dropped".
- Before the fix only handed paths were dropped. A recorded hub whose worktrees all fail `lymcwd.ResolveWorktree` (for example a git error) now disappears from every panel, with no cause and no way forward.
- This contradicts D3's own "A hub or record that cannot be read shows a one-line cause in the panels that need it" and its acceptance row "a hub with an unreadable record shows its cause while the others render".
- Evidence: `primeOfHub` returns "no worktree of the hub %s resolves, so its prime is unknown" (`internal/machinecli/forget.go`). The fix discards that refusal for recorded hubs instead of showing it.
- Needed: show a recorded hub that fails the resolve with that cause, and drop only handed paths.

No throwaway repositories were created.

Tool calls:
1. Grepped `internal/hubgeom` imports of `fabriclayout` and the test files that use `hubforge`. My context lacked whether the moved resolver's import fits `hubgeom`, and which tier the D15 tier0 row could use. It fits (`hubgeom` already imports `fabriclayout`). The tier question was not settled, so I raised no finding on it.
