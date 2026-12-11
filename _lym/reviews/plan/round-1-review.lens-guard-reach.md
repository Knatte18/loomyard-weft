```yaml
lens: guard-reach
outcome: reported
```

Task: guard-reach lens. For each guard, refusal or branch the cards add, I traced whether real entry points can reach it and whether the site it guards comes back unguarded elsewhere.

**Per guard, reachable or not**

- **Card 1**
  - `planReconcile` spares record-bound panes: reachable. A tent rewrites reed.json, then any later reconcile reads it.
  - `restoreRecordBindings` in `Resume`, in `AddStrandUnless`'s IfAbsent branch and in `reclaimDeadNameLocked`: reachable. But the replaced-pane kill it guards also happens on default-mode `RelaunchStrand` launches, which nothing guards (F3).
- **Card 2**
  - Record-pane branches in `RemoveStrand`, `EndStrandProcess` and `launchStrandLocked`: reachable through the broker's end and the runner's relaunch. Other kill sites stay outside the mode (F2).
  - `ReplayHeldStrand` unknown-strand refusal: reachable. A strand removed between `Decide` and the run hits it.
  - `ReplayHeldStrand` not-held refusal: reachable. Every unbound strand that is not held hits it: a pane that died, or a server that was reborn.
- **Card 3**
  - The `required` branches in `launchWithTenter` and `reviveLine`: the state almost never occurs (F6), and the gated kinds' runners lack the flag (F5).
  - `RelaunchUnderAccount`'s no-run-record refusal: reachable, for a strand reed added that shuttle never ran.
- **Card 4**
  - Other-area refusal and the `Gone` poll: reachable.
  - Nil `Broker`: a fail-loud wiring guard, so it is exempt.
- **Card 6, `Decide`**
  - Off Linux, program sender, a role that is neither orch nor task, the scope refusals, an orch-role start, a role that fails `agentname.ValidateRole`, an output file outside the target, an unregistered engine, a refused field, an unknown gated kind, a gated start carrying a spec or prompt, the switch off, a relaunch kind outside the three, and an end of an unbound target: all reachable.
  - No tenter found: effectively unreachable (F6).
  - A relaunch target that holds a binding: reachable. It is the normal state of `loom-resume`'s real target, so it shuts that kind out (F1).
  - `Join`: reachable.
- **Card 6, `Place`**
  - A peer in no pane, and a pane no record binds: reachable.
  - A pane that matches with a differing pid, and two records naming one pane: reachable after a server rebirth, where they also refuse a caller whose own record matches (F4).
- **Card 7**: a request that does not decode, and a peer that exited: reachable.
- **Card 8**
  - Unresolved target, missing request, a kind that is not held, and the `loom-step` arm refusal: reachable.
  - The runner's no-tenter pre-check: effectively unreachable (F6).
- **Card 10**: switch on, switch off and switch unreadable: all reachable.

**Findings**

**F1 — BLOCKING, design, card 6 `Decide` / card 8 `loom-resume`.** `loom-resume` can only be served in a state that practically never occurs.
- Its real target is a live, parked driver. Evidence:
  - `internal/loomcli/driverresume.go` says `resumeParkedDriver` "resumes the live, parked driver".
  - `internal/loomcli/resume.go:115-153` requires `driverLive` before it resumes.
- A live driver's record holds a binding, so `Decide`'s rule (a relaunch target must hold no binding) refuses it.
- The served path needs the driver held. The only `EndStrandProcess` caller is `stopForRelaunch` (`internal/shuttleengine/stop.go:147`). It leaves a strand held only for the length of an account relaunch, or after one that failed.

**F2 — MEDIUM, consistency, card 2 / overview Shared Decision "The record's pane, handed to reed".** Record-pane mode does not cover every kill site.
- Two sites still kill the pane ids `removeStrandLocked` reads from reed.json:
  - `reclaimDeadNameLocked` (`internal/reedengine/strand.go:297-301`).
  - `ReplaceStrand` (`internal/reedengine/replace.go:63-69`).
- The reclaim is reachable in record mode. The runner's ungated start adds a strand whose role name a held or unbound holder has; that holder's record holds no binding, so card 1's restore changes nothing. The liveness check then fails, and the reclaim kills the pane a tent wrote into reed.json.
- Fix: card 2 brings both kill lists under `recordPaneLocked`.

**F3 — MEDIUM, consistency, card 1 Intent ("no other strand's launch replaces it").** The replaced-pane kill stays unguarded outside `Resume`, IfAbsent and the reclaim.
- `launchStrandLocked` takes `previousPaneID` from reed.json and kills it (`internal/reedengine/spawn.go:96-103`). `RelaunchStrand` reaches this in default mode (`internal/reedengine/hold.go:117`).
- The tent's move:
  - It writes live strand B's pane into held strand A's `PaneID`, with A listed ahead of B.
  - `clearConflictingPaneBindings` (`internal/reedengine/reconcile.go:188-206`) keeps the first writer, so A keeps the pane and B's binding is cleared.
  - A host-side default-mode relaunch of A then kills B's record-bound pane.
- Fix: run the restore in `launchStrandLocked`, or narrow card 1's claim to the paths it does guard.

**F4 — MEDIUM, design, card 6 `Place`.** A stale record of another worktree refuses a caller whose own record matches.
- `clearAllPaneBindingsLocked` clears only the records of its own engine's anchor, and only on that engine's next op after a rebirth (`internal/reedengine/identity.go:190-197`; callers `lifecycle.go:689`, `:797`, `generation.go:153`).
- Other worktrees' records keep bindings that name reborn pane ids. Card 6 refuses when a record's pane matches but its pid differs, and when more than one record binds the pane.
- Fix: keep only the records whose pane and pid both match; refuse on none, or on more than one.

**F5 — MEDIUM, consistency, card 3 Intent / card 8.** The required-tenter guard does not reach the gated kinds.
- Card 8 sets `RequireTenter`, `RevivalWrapRequiringTenter` and `TakePanesFromRecords` on its own runner and engine only.
- The gated kinds run on runners their own wiring builds:
  - `webster` on webstercli's `c.runner` and `c.masterStarter` (`internal/webstercli/run.go:23-35`).
  - `loom-step`, `loom-arbiter` and `loom-driver` on loom's `c.arm` stack (`internal/loomcli/wiring.go:1427`).
- So card 3's claim that "the guard holds for … a gated kind's starts" is false; those runners keep warn-and-go and reed.json kills. F6 limits the tenter half of this.

**F6 — LOW, design, cards 3, 6 and 8 no-tenter refusals.** The state these refusals guard almost never occurs.
- On Linux, `tenting.Look()` answers `os.Executable` (`internal/tenting/tenting.go:299-317`, `internal/selfexec/binary.go:48-68`). That reads `/proc/self/exe` and does not fail after a binary replace.
- The other cause the refusals name, a host off Linux, is caught first by `Decide`'s off-Linux refusal. The daemon and the runner share one host's OS.
- So the refusals fire only when `/proc/self/exe` cannot be read. Their way forward should drop the off-Linux cause.

Tool calls:
1. Grepped for `EndStrandProcess` callers, every reedengine kill-pane site and the `clearAllPaneBindingsLocked` callers, to settle F1, F2 and F4; my context showed none of their callers.
2. Read `ReplaceStrand`'s doc lines and grepped its callers, to settle F2; it lay outside the manifest.

I created no throwaway repository.
