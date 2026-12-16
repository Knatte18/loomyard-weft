```yaml
lens: board-scope
outcome: reported
```

Board-scope review of the decision record and support log of `loomyard-tenter-grants-lyt`: how well they fit the board.

**Findings**

1. MEDIUM, design (D3, D4, Auto-mode assumptions): the entry's goal of starting runs holds only while the sandbox's dobby is up.
   - The entry's idea says the verbs cover "starting and resuming runs".
   - D4 leaves out `lym beam start|stop`, and the Auto-mode assumptions take it that the dobby is already up.
   - An Open risks line admits that a sandbox whose dobby is down cannot start runs.
   - So a sandbox with its dobby down leaves this goal point unmet.
   - Fix, either way: name the admitted way to release a task so the dobby takes it (`board set-status` with null, `board queue`), or admit starting the dobby without the orch.
   - Then state in D3 which row starts a run, not just that the dobby will take it.

2. MEDIUM, consistency (D4, D5): the design conflicts with `tenting-shim-only` (T9).
   - T9 gives `shuttle.tenting` a third state, `shim`, that runs agents with no tenter confinement.
   - D5 treats the switch as on or off, and its exception spells `tenting=true`.
   - If T9 lands first, a sandbox at `shim` would read as on, so writes would be admitted to a hub whose runs run unconfined.
   - D4's "confines less than it does now" also needs an order over the states.
   - Fix: D5 should admit writes only while the value confines fully, and D4 should rank the states (full above shim above off), so either landing order holds.

3. MEDIUM, design (Scope, PATTERN changes): the new host exit is not added to the list of what a tent can reach.
   - The closed-area project's aim asks for a short, plainly listed set of what an agent can reach outside, each host exit named.
   - The record adds a host exit, a lym child run on the host against another hub, but changes only `PATTERN-strand-broker`.
   - The shipped agent policy header has a "What a session can still reach" list, and that list does not gain the sandbox route.
   - Fix: add a Review criterion that the policy header's list in `internal/tenting/agentpolicy/grants.yaml`, or whichever list holds each exit, names the `lym sandbox` route.

4. LOW, consistency (Open risks): the first line on `area-trial-sandboxes-round-3` is a description, not a risk.
   - T3's record has its writer drive the sandboxes "through `lym` verbs" from its own untented pane.
   - The record says this run leaves that route as it is, so nothing waits on the parent; the line belongs in Constraints or the support log.

**Goal points of the entry**
- A tented agent drives its sandboxes through lym verbs alone, for every hub with sandboxes: met (Goal, D1).
- No filesystem grant on a sandbox: met (Scope Out, D2).
- The broker checks that the agent's hub lists the target in `creel.sandbox_hubs`, as `internal/sandboxhub` judges: met (D2).
- Board writes, config writes, `tender pause|resume|revive`, `drift defer`, and reads of status and records: met (D3, D6).
- Starting and resuming runs: resuming is met (`loom resume`, `tender resume`); starting is only partly met (finding 1).
- A config write of a key lym runs as a command or program path is refused: met (D4, Executable and Sourced file).
- A write of the sandbox's `creel.yaml` is refused: met (D4).
- Sandbox code changes only through the sandbox's own tasks: met (D3's bound).
- `_tenter/` changes only through the operator's `lym tenter approve`: met (D3's bound).
- The admitted verbs and refused keys are settled in Discussion: met (D3, D4).

**Entries, peers and parent commits checked**
- `area-trial-sandboxes-round-3` (peer, Darn-Write, record read): no conflict; it drives the sandboxes from an untented pane, which this run leaves unchanged.
- `tenting-shim-only` (T9): conflict, finding 2.
- `gitshim-faster-commit` (T8): none.
- `closed-area` (P7, the task's project): its aim is only partly met, finding 3.
- `farm-own-boundary` (peer): none.
- `tenter-check-slow-loose-objects`, `step-loop-idle-stalled-unbounded` and `step-loops-sigterm-unrecorded`: none.
- Parent commits: `lym loom peers` lists none.

**Decision notes**: the board list shows no `Decision for loomyard-tenter-grants-lyt:` note, and the record has no Added after Discussion entries.

**Tool calls**
- Read `area-trial-sandboxes-round-3`'s decision record from its weft worktree. My context had only that run's board body, not its record.
