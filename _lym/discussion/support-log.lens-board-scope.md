```yaml
lens: board-scope
outcome: reported
```

Lens board-scope: I checked the record against the board entry, the touching entries, its peers and any decision notes.

**Findings**

1. **MEDIUM, D10 (tenting switch), class `consistency`.** D10 fixes where the switch writes: the prime's `shuttle.tenting`, through `lym config shuttle --set`. Note `tenting-na-without-landlock` (F2) says its reed switch writes `shuttle.tenting` "at the layer the operator picks". So the view's switch and F2's switch would write different layers for the same setting. Since `shuttle` is a per-worktree module, "the hub's tenting" in the spec is not one value either.
   - Evidence: D10's text, and F2's body under "Reed switch".
   - Fix: D10 names the layer F2's switch writes, or states that both switches write one layer and which one.

2. **LOW, Scope "Out" and Open risks (gate runs sent here by other machines), class `decision`.** The entry makes those rows conditional on `lym-peer-mesh` ("once a machine can farm for its peers"). The record leaves them out and raises the question under Open risks, which is the right channel.
   - Question for the parent: should this task build the `gate-runs` row source for runs a farm on this machine holds for other machines now, or leave it to the work `lym-peer-mesh` becomes? That note's idea includes a farm-only machine's window "which machine and hub runs which gate on it, and how far each has come", which overlaps D6 and D7.
   - Evidence: the entry's second wish, and the `lym-peer-mesh` body.

**Goal points of the entry**
- Build the view the spec draws, served by lym's own server, with panels that refresh live: met (D1, D4, D10 to D13).
- The three wishes are panels or pages of one view, never views of their own: met (D5, D6, D8).
- Every hub on the machine with its running runs, its halts and what waits for the operator: met (D3, D5).
- Gate tier runs in flight and just ended, with worktree, tier, host and result, for runs started here, local or farm: met (D6, D7).
- The same for runs other machines send here once `lym-peer-mesh` exists: left out and raised in Open risks (finding 2).
- Farm connected, `beam.gate_host` mode, active throttle with its end time, and a toggle running the `lym gate farm throttle` verb: met (D8).
- Hubs on other machines are out of scope: honoured (Scope "Out").
- Discussion point, where the server comes from and what becomes of the board viewer: met (D1, D12).
- Discussion point, how the view reads every hub and whether one server serves them all: met (D1, D3).
- Discussion point, what "how far it has come" shows: met (D7).
- Discussion point, the order of the parts so the first part is usable: met (D15).

**Entries, peers and parent commits checked**
- `tenting-na-without-landlock` (F2): the layer conflict in finding 1. Leaving the `n/a` state to F2 is no conflict.
- `lym-peer-mesh` (F4): the overlap in finding 2, already raised by the record.
- `farm-two-machine-builds` (T10) record: no conflict. It adds Hello serials to the listener's state record and installs binaries on linked machines. D8 only reads the listener state record, and D1's exit when its binary is replaced handles a deploy.
- Peer `tent-git-grants-drop`: no conflict.
- Peer `fabric-pull-spins-after-rev-list`: no conflict.
- Peer `machine-setup-report`: no conflict. Its edit of `pattern/PATTERN-cli-cobra.md` overlaps by text only.
- Parent commits: `lym loom peers` lists none.

**Decision notes:** the board has no `Decision for hub-view:` note, and the record has no `Added after Discussion` entries. I could reach every note I looked for.

**Tool calls made**
- I ran `lym board get tenting-na-without-landlock` and read the head of `farm-two-machine-builds`' decision record. My context held only the list line for F2, and only the board body for T10, not its record.
