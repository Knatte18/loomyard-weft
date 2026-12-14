```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end on one concrete case.

**Decisions walked**

- D1: case `lym view open` in hub A, then the binary is replaced while an A1 `resume` child is in flight. **Broken.** The re-exec meets the in-flight child and the instance lock, and the record says nothing about either (F3).
- D2: case launcher `file://` page → `/auth?token&hub` → `Set-Cookie SameSite=Strict` → 302 to `/h/A/l/now`. **At risk.** The redirect hop's cookie delivery is unpinned (F1).
- D3: case a hub handed by `open` that has no registry entry, plus a stale registry entry. **Held.**
- D4: case `/h/A/l/now` with the shipped template, and a tile below its smallest size. **Held.**
- D5: case a hub with one halted run and two running. **Held.**
- D6: case a local waiter, a local holder, a farm holder and a 1 h record. **Broken.** A waiting local run's row has no worktree or slug (F2). The local-plus-farm dedupe has a mismatch (F7).
- D7: case a held local tier1 run with gate key `card`, and a farm run with `expected_seconds` 0. **Held.**
- D8: case "farm off" clicked in hub A's view while beam B's `beam.yaml` holds `gate_host: farm-first`. **Broken** (F4). "D10's locked setting path" does not exist for this key (F5). A hub paired with two farm machines is a further gap (F8).
- D9: case A3 "satisfied" answered for run X from a server whose env carries an orch strand. **Held**, as far as the child's env goes.
- D10: case the autonomy click at `halts`. **Partly.** The setter as it stands cannot be called as D10 says (F5). Tenting via `--layer default` from the prime **held**.
- D11: case one A1 halt with `circling continue`, `resume` and `goto`. **Held.** The verbs exist: `internal/loomcli/circling.go`, `internal/loomcli/resume.go`, `loomcli/cli.go:516`.
- D12: case an edit write from the Board layout. **Held**, as in-process writes like `boardserve/write.go`.
- D13, D14: case R5 rendering a record. **Held.**
- D15: case `lym view open --dev ./x` while a non-dev server already runs. **Not met** (F6).
- D16: case part 1 alone. **Partly.** The A4 and A6 "link to the run" have no Runs layout in part 1 (F9).
- D17, D18: review checks only. **Held.**

**Findings**

**F1 — MEDIUM, design, D2 (decision-record.md:60-61).**
- The `/auth` flow assumes a `SameSite=Strict` cookie set on a 302 reaches the redirected request. That request belongs to a navigation the `file://` launcher started, which is cross-site.
- Browsers that judge SameSite over the whole redirect chain withhold the cookie. The first page load would then be refused.
- No observed result or pin is recorded.
- The flow also moves the token from the board server's fragment into a query string, so it lands in browser history. The board server's version is at `internal/boardserve/state.go` (WriteLauncher, "token travels in the fragment").

**F2 — MEDIUM, design, D6 first bullet (decision-record.md:124, 132).**
- Each row must show "hub, slug or worktree". A local waiting run is read from `gateslot`'s queue tickets.
- A `Waiter` holds only priority, tier, gate key, slots, pid and started. It has no worktree or slug (`internal/gateslot/priority.go:72-85`).
- So a waiting local row cannot name its worktree.

**F3 — MEDIUM, design, D1 re-exec (decision-record.md:47-49).**
- selfexec states the new image keeps the children but none of the goroutines that waited on them. A caller must run `proc.ReapInheritedChildren`.
- So a D9 child in flight loses its waiting request. Its refusal or result never reaches the item, and nothing reaps it.
- The single-instance lock fd also closes across exec, so a concurrent `open` can start a second server in that window.
- The record says nothing about either. Evidence: `internal/selfexec/doc.go` ("The new image keeps the process's children…"), PATTERN-child-processes "Reap children".

**F4 — MEDIUM, design, D8 farm switch (decision-record.md:154).**
- `beam.gate_host` is a per-task setting (`internal/beamsetting/beamsetting.go:1-3, 38-41`). A beam's `beam.yaml` or a task's `run_settings` overrides the prime's value.
- So "off writes `local`" in the hub's prime does not keep beam or task runs off the farm. The spec says off "places every tier run on this machine" (spec.md:121).
- The switch also redraws "local" from the prime's value while beam runs still go to the farm.

**F5 — MEDIUM, consistency, D8 vs D10 (decision-record.md:156, 187-189).**
- D8 routes `beam.gate_host` writes "through D10's locked setting path".
- That setter, `setAutonomy`, is fixed to `AutonomyKey`. It reads back through `hubgeom.AutonomyWithRefusal` and records the fixed `--why` "an autonomy button on reed's status bar".
- It resolves its worktree with `lymcwd.ResolveWorktree(dir)`, which D3's engine may not import.
- So the path D8 names does not exist for `gate_host`, and D10's call needs a different signature than the code has. Evidence: `internal/beamcli/autonomytoggle.go` (autonomySetWhy, setAutonomy).

**F6 — LOW, design, D15 (decision-record.md:233-235).**
- `lym view open --dev <dir>` "passes it on", but `open` only "makes sure the server runs" (D1).
- With a non-dev server already live, the flag reaches nothing. The record does not say whether `open` restarts the server, refuses, or ignores the flag.

**F7 — LOW, consistency, D6 dedupe (decision-record.md:131).**
- The rule is "same worktree and tier".
- A farm `QueueHolder.Worktree` is the worktree root (`internal/farmwire/runmessages.go:29-31`, set from `e.request.root` in `internal/gatecli/farmchoice.go:299`). A local `Holder.Worktree` may be "the anchored directory inside it" (`internal/gateslot/pool.go`, Holder).
- A plain comparison misses the match.
- Also, a farm lease holds no pool slot (`gateslot/doc.go`, "A farm lease holds no slot of the pool"). So when the both-holders case arises is unstated.

**F8 — LOW, design, D8 throttle (decision-record.md:153).**
- The action shape `lym gate farm throttle on --for <duration>` names no farm machine.
- With two farm machines paired to the hub, `pickFarmMachine` needs a name, and the verb takes one positional argument (`internal/gatecli/farmthrottle.go:442`).
- So a per-machine throttle row cannot drive its own machine.

**F9 — LOW, consistency, D16 part 1 vs D11 (decision-record.md:186, 241).**
- H1's links are deferred until the Runs layout exists, but the A4 and A6 items, static "with a link to the run" (spec.md:108), ship in part 1.
- No Runs layout exists then, so those links are dead.

**Tool calls**

1. grep of gatecli/farmlisten holder `Worktree` sources and of the loom settling verbs: the farm holder's worktree source and the A1 verbs were not in the manifest.
2. grep of `farmwire` `LeaseRequest.Worktree` and its setter, and of the `Waiters()` readers: the farm worktree's form was not in the manifest.
3. grep for the `circling` verbs, for strand-env reads in `boardengine`, and for the throttle verb's args: the A1 verbs and the throttle's argument shape were not in the manifest.

I created no throwaway repositories.
