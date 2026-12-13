```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each change, I list everything that reads or describes it and whether the diff keeps that consistent.

**Per change, the set found:**

- **`farmwire.LeaseRequest.Worktree` is now a checked worktree root, not a free label.**
  - Readers: `farmserve/scheduler.go:373`, the queue report, still uses it only as a label. Covered.
  - Senders: `gatecli/farmchoice.go:273` and `:334` send `e.request.root`, which is `location.WorktreePath()`. Checkout roots and plain worktrees are barred from the farm (`farmcore/placement.go:108-111`). Covered.
  - Field comment: updated in `runmessages.go:29-30`. Covered.
- **New field `farmlisten.Options.PeerWorktree`.**
  - Production caller: `gatecli/farm.go:225`. Covered.
  - Test caller: `TestSocket_TentedPeer` through `startOnFreePort`'s option func. Covered.
  - No other `farmlisten.Run` caller exists (grep for `PeerWorktree` turned up only these). Covered.
- **New refusal texts in `peerRefusal`.**
  - Each carries `way forward`, or the strand broker's `Refusal.Error` adds one (`strandbroker/refusal.go:58`). Covered.
  - Asserted in `tentpeer_linux_test.go`. Covered.
- **farmlisten package doc's statement about tented callers.**
  - Rewritten in `doc.go:149-158`. A grep for the old wording ("neither checks the worktree", "renders a run's commands") finds no stale copy elsewhere. Covered.
- **strandbroker: `ancestryOf`, `primeLocation` and `hubWorktrees` turned from methods into functions, and `gatherPlacement` extracted.**
  - Callers: `handler.go` and `handlerfacts.go`, both updated.
  - Tests: none of the strandbroker test files reference the old names.
  - The broker's engine wiring (`creelcli` `wireBroker` → `wireShuttle` → `wireReed`) builds its engine by a different route from `Placer`'s `hostReed`. Both list the same server's panes, so I raise no finding. Covered.
- **New exported `strandbroker.Placer`.**
  - The package doc's Placement section names it. Covered.
  - The package doc's opening paragraph is not updated. Not covered: finding 3.
- **New section "Tented gate calls" in `pattern/PATTERN-gate-farm.md`.**
  - The `PATTERN.md:50` index line is not updated. Not covered: finding 1.
  - The "held by" convention is not followed for every clause. Not covered: finding 2.
  - `PATTERN-strand-broker.md`'s "The tent check" lists strand identity records among the guard directories no tent can write. That supports the "records no tent writes" claim. Covered.
- **Commit message and the change description (`summary.md`).**
  - No trailers, and none is needed: no `Pattern-Departure`, `Loosened-Check` or `Root-Cause` case applies.
  - The claims match the diff: the SO_PEERCRED read, an unreadable peer counting as tented, and the protocol version unchanged. Covered.
- **Declared PATTERN changes:** the directive declares none. Nothing to check.

**Findings:**

1. **LOW · consistency · `PATTERN.md:50`**
   - Summary: the diff adds a new rule to PATTERN-gate-farm's background: a tented call's lease must name its own worktree, placed by `strandbroker.Placer`, and run commands are relayed as sent. The index line still describes only the farm run, so a reader of the index never learns of the new rule.
   - Evidence: `PATTERN.md:50` against `pattern/PATTERN-gate-farm.md:30-42`.
2. **LOW · consistency · `pattern/PATTERN-gate-farm.md:34-42`**
   - Summary: the file says "Each clause below names what holds it" (line 9). In the new section:
     - The second bullet (relaying commands as sent) names nothing that holds it.
     - The first bullet names `TestSocket_TentedPeer`. That test fakes `PeerWorktree`, so it does not hold the clause's placement through `strandbroker.Placer` or the "no tent writes" claim. Those should read "held by review alone", or name `TestTentReach` from PATTERN-strand-broker for the records' write guard.
   - The new section also has no `Rule:` line, unlike its sibling section.
   - Evidence: `pattern/PATTERN-gate-farm.md:9`, `:34-42`; diff piece 001 test hunk.
3. **NIT · consistency · `internal/strandbroker/doc.go:1-5`**
   - Summary: the package doc's opening still says the package holds the rules by which a tented session asks the host to act on strands, and that "The Handler is the shell that does the I/O". `Placer` is now a second I/O shell serving a host service, the farm listener. Only the Placement paragraph mentions it, so the opening paragraph no longer describes the package.
   - Evidence: `internal/strandbroker/doc.go:1-5`, `:26-27`.

No throwaway repositories were created.

Tool calls:
1. grep for stale "checks the worktree" / "free-text" wording, strandbroker mentions in `pattern/` and `PATTERN.md`, and strandbroker importers: to find leftover prose and rule documents outside the diff.
2. `pattern/PATTERN-strand-broker.md`, the strandbroker `doc.go` head and the `PATTERN.md` index lines: the rule documents describing the changed packages were not in my context.
3. `creelcli/daemon.go` `wireBroker`, plus a grep of strandbroker tests for the old names: to compare the broker's engine wiring with `Placer`'s and find test references to the old methods.
4. grep for `wireShuttle`: to locate how the broker builds its reed engine.
5. `creelcli/delivery.go:121-160`: the `wireShuttle` body, to confirm the broker's engine comes from `wireReed`.
