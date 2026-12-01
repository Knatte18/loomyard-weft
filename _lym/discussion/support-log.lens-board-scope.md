```yaml
lens: board-scope
outcome: reported
```

Lens: board-scope. I checked the record against the entry body, the board, peers and the touching entries.

**Goal points of the entry**
- Every entry, task and project alike, carries `account`: met for tasks and plain projects (D1). A beam's value is in its `beam.yaml`, which the entry allows. Notes are not addressed (finding 1).
- Values `default`, a number or `auto`, with `default` meaning `~/.claude` and no `CLAUDE_CONFIG_DIR`: met (D3, D4, D7).
- Numbered directories `~/.claude-account&lt;n&gt;`, account 1 included, numbered per machine: met (D4).
- `auto` decides at spawn, by most quota left, with no weights and an unread account counting as unused: met (D5, D8).
- An orch or beam session runs under its own project's value, replacing the beams pin: met (D6).
- A fixed account never switches and waits for its reset: met (D9). `lym claude account set` stays an explicit operator move, which the entry does not rule out.
- A missing or logged-out directory stops the run with an error naming it, with no fallback: met (D5).
- Inheritance runs through the project tree to P0, and setting P0 to 1 keeps the hub on account 1: met (D2, D3), with P0's value in the prime's `beam.yaml`.
- One mechanism, with the existing per-task settings moved onto it, so a plain project can set `autonomy` and `pull_request`: met (D2).
- A project with a worktree keeps its value in `beam.yaml`; a plain project, and an entry before its worktree exists, keep it on the entry: met (D2).
- The change stays small, with keys, values and checks unchanged: met (D2, D3).
- Idea points (the column, `upsert` and `promote`, resolution at batten, the hub account file row, dropping names, weights and pins, switching only `auto`): met (D1, D4, D5, D9, D11).

**Entries, peers and parent commits checked**
- `account-quota-in-overview`: it follows this task, and the record defers the quota display to it. D7's readings for `default` serve it. No conflict.
- `beam-move-board-drop-order`: the `hubreconcile` default-to-prime walk covers `beam.account` once D3 adds it to the per-task keys. No conflict.
- `dobby-tick-judges-all-runs`: it wants one board read per tick. The record's Constraint keeps the chain build to the board read once per tick, which aligns. No conflict.
- `pull-request-drop-merge-in`: it changes `beam.pull_request`'s values, and D2 keeps each key's values as they are. No conflict.
- Peers `fabric-core-records-guards`, `farm-tier-run` (which touches `internal/lymdirs/dirs.go`, a text overlap only), `darn-asks-parent-deferred-428132`, `one-link-per-gate-call` and `creel-daemon-idle-cpu`: none conflicts.
- `lym loom peers` lists no parent commits.

**Decision notes**: none titled `Decision for board-entry-claude-account:` is on the board. There are no `Added after Discussion` entries. The operator decision relayed by creel #4300 is recorded as D13.

**Findings**

1. LOW, D1: the entry says "every entry … carries an `account` field", but D1 names only tasks and plain projects and says nothing on notes. `lym board promote --account` sets the field at promotion, but a note's own field is neither allowed nor refused. Evidence: the entry body's "The account field" bullet; D1's wording "A task and a plain project may carry it". Fix: state whether a note may carry `account`, which would be kept on promotion, or is refused with a way forward.

2. LOW, class `decision`, Open risks: should the landing refuse every Claude launch, the prime orch included, on a machine whose machine layer still holds the old `claude.accounts` list or `claude.account_pins`, until the operator rewrites the file? The other path is a coordinated deploy step the parent schedules. The entry rules that names, weights and pins are dropped, but not how a live hub gets through the cut-over. The record already raises this under Open risks; it is repeated here only so it is routed to the parent as a question.

Tool calls beyond context:
- `lym board get` for `dobby-tick-judges-all-runs` and `pull-request-drop-merge-in`, in one call: the entries touching the dobby tick's board reads and the per-task key values were not in context.
