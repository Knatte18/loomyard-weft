```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes on one concrete input.

**Functions and branches, with the case run**

- `tmuxrec.PlayOutside`, missing name: `Embedded` errors and `t.Fatalf` stops the test before any replay exists. Correct.
- `tmuxrec.PlayOutside`, recording from another OS: `t.Skipf` runs before the cleanup is registered, so a skipped test checks nothing. Correct.
- `tmuxrec.PlayOutside`, Linux, `session-not-started`, a hubforge session name:
  - `NewReplay` binds `{session}` in args, stdin, out, err and unit. `{hub}`, `{tmp}` and `{shell}` stay literal, and no `has-session` call holds them.
  - The first `has-session -t =&lt;name&gt;` matches call 0 and the second matches call 1.
  - Every later one stops at `-V`, which is a read in `readVerbs` (`tmuxrec.go:81-85`). It then falls to the backward scan and matches call 1 again, so repeated probes are always answered. Correct.
- `tmuxrec.PlayOutside`, a reed whose session name differs from the bound one: its `has-session` goes unanswered. `refuseLocked` records it and the call returns an error. `Status` wraps it as "check session", so the error is not `ErrNoSession`. `worktreeStrands` then returns a named step error, `Strands` fails, and the cleanup `t.Errorf` lists the call (`tmuxrec.go:374-403`, `delivery.go:343-349`). The failure is loud, not swallowed. Correct.
- `tmuxrec.PlayOutside` cleanup order: it is registered before the `t.Cleanup` that cancels the daemon and waits on `done` (`notifystamp_integration_test.go:69,81-84`). LIFO order means the daemon stops before `Unanswered` is read. The same holds in battencli. Correct.
- `tmuxrec.PlayOutside` concurrency: the delivery workers call `Strands` at once and share one replay. `answer`, `refuseLocked` and `Unanswered` all run under `r.mu`. Correct.
- `newSession` bindings with `{session}: "pr-session"`:
  - Recorder side: `placehold` replaces the longest value first, so the hub path, then `pr-session`, then `/tmp`. A worktree path becomes `{hub}/{session}`, which matches the hand edits.
  - Stdin keeps only `{hub}` (`record.go:242`). No stdin field holds `pr-session`; the one stdin is "Read the review comments...".
  - Readings' strand names (`tr:pr-reviewer`) are not placeheld, and none holds `pr-session`. No `pr-session` is left in testdata.
  - Replay side: no bound value contains a placeholder, so the random map order of `bind` gives the same result. Correct.
- `checkNameBindings` with the new binding: it still guards user and host names against `WorktreeName`. The new value does not change that check. Correct.
- `NewHubDelivery(hubPath, reedengine.Outside{})` in `serveDaemon` and `HubStrands`: `NewOver` with every Outside field nil leaves the real tmux, `PaneProcessAge`, `CapProcessMemory` and `newGUID`. That is identical to `New` (`lock.go:112-150`). Correct.
- `NewHubDelivery` with a replay outside: `toldTmux` is true and `floorLine` is "tmux 3.6", so no live `-V` probe is needed. The tier1 run left no unanswered call. Correct.
- `newHubDelivery` and `wireShuttle` with the added `outside` parameter: it is threaded unchanged into `NewOver`. The stub path passes `nil` for `enginesFor` and replaces `wire`, so that path never runs. Correct.
- `worktreeStrands` on a worktree with no reed state or no strands: it returns nil before wiring, so the replay is never asked. This is what keeps the pair worktree in `TestPRReviewGateFailureMail` silent (`delivery.go:336-338`). Correct.
- `worktreeStrands` on the prime with strands while the session is absent:
  - `requireSessionLocked` gets `has-session` exit 1, so `up` is false.
  - `PaneGeneration` is zero, and the passing run shows the foreign-session check makes no call.
  - It returns `noSessionError`, which maps to `ErrNoSession`, then to an empty status, and every strand reads `Live: false` (`lifecycle.go:1285-1305`, `delivery.go:344-346`). Correct.
- loomcli `startNoticeOrch(t, h, once, again)`: reed state holds `g1` as orch-held, `g2` as `pr-once` and `g3` as `pr-again`, with unique guids. A post to `tr:pr-gone` is refused as unknown because no worktree lists it. Correct.
- loomcli `startNoticeOrch(t, h)` with no others: the loop does not run and only `g1` is saved. The two callers at lines 132 and 207 used none of the removed return values. Correct.
- battencli `startNoticeOrch`: same path with one strand; the `ReedGeometry` failure goes to `t.Fatalf`. Correct.
- `smoke_llm_test.go` and `smoke_helpers_test.go` callers pass a zero outside, so their behaviour is unchanged. Correct.

**Findings**

None. Every case above gave the right result, and no failure path swallowed or misreported an error or left state inconsistent.

**Tool calls**

None. My context already held every definition and call site this lens needed.
