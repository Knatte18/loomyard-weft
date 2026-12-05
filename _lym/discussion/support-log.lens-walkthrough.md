```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: each decision run end to end on one concrete case, checking that each step gets what the step before it produces.

**Findings**

1. **MEDIUM — D4: the driver's extra-round continue is refused by the existing hard-cap guard.**
   - Case: Code-Review reaches round 4 (`loom.review.hard_max_bounces` defaults to 4) with an open BLOCKING finding at `full`. The driver "records a continue for one further round".
   - Evidence: `internal/loomcli/circling.go:133` says "`continue` also refuses a round at or past its perch's hard cap, whoever asks". Line 204 refuses with "no review round runs past it".
   - Fix: D4 must name a mechanism. Either the grant raises that segment's effective hard cap by one, and both the refusal and `driverules.go:301` read the raised cap, or the driver's continue bypasses the cap check.
   - As written, the grant ends in a refusal and the stop goes to the operator as today. D4's purpose is missed.

2. **MEDIUM — D1: a batched `hand-back` gets chased and then posted as severe long before the flush.**
   - Case: an operator sets `beam.orch_wake_batched` to include `hand-back`, with `beam.report_batch_min` at 60. A Code-Bouncer hand-back is halted at t=0.
   - Evidence: `internal/dobbyengine/template.yaml:18` gives `halt_chase_min: 10`. "A halt handed to the orch … stands before dobby chases the orch once … under full, a stall still standing this many minutes after the chase is posted to Slack as a severe halt."
   - Timeline: the `chase` class is not batched, so the chase wakes the orch at t=10. The halt is posted to the operator as severe at t=20. The flush only comes at t=60.
   - The record's line "the stall chase still counts from the halt" admits this but does not bound it. Batching `hand-back` therefore produces a wake plus a severe post instead of one batched line.
   - Fix: either the chase clock for a batched class starts at the flush, or `hand-back` is excluded from the batchable classes.

3. **MEDIUM — D1: the flush cannot tell which events belong to its own worktree from the event record alone.**
   - Case: two worktrees at `full` (two beams), each with a dobby. Both flushes read `_bolt/_lym/events/hub-events.jsonl`, which is hub-wide.
   - Evidence: `internal/hubevents/event.go:107-115` has the fields time, id, machine, actor, handle, slug, kind, what and why. There is no worktree, beam or parent field.
   - The record adds only `class`. Without a slug-to-parent-worktree lookup, or a beam field on the event, each dobby would report the other beam's landings and settles, or both would.
   - Fix: name how the flush scopes events, for example by the event's slug against its own worktree's runs on the board, or by a new field.

4. **MEDIUM — D5: the driver has no structured cause to tell a budget-only landing halt from a spent fixer.**
   - Case: the `landing-lock-rerun-waste` halt. The driver sees a blocked Finalize with a Stuck-with-Halt carrying `LandingStopPrefix`. `lymClassOf` returns `""`, and `classOf` maps it to `ClassLanding`. That is in my context from the subagent research.
   - The only text that distinguishes "only failures are test packages over their time budget" or memory-pressure from the other causes is the free-text reason in the drive report.
   - D5 does not say where the driver gets the transient/non-transient split. Matching on prose would breach PATTERN-sole-parsers.
   - Fix: D5 names a typed landing-halt cause, or class, that landingshed records and the driver reads.

5. **LOW — D9: a triage batch can hold notes at several autonomy levels.**
   - Case: triage fires with notes whose chain sets `halts`, alongside notes at `full`.
   - Evidence: `role-triage.md` says "one line per autonomy level among the notes".
   - D9 starts the agent "on the batch". It should say the agent takes only the `full`-level notes, and the `[dobby triage]` line still goes to the orch for the others. Otherwise `darn-from-triage` is taken by `lym` for a note whose level answers `orch`.

6. **LOW — D3 at the hard cap: a ruling that leaves the fixer work has no closing verb.**
   - Case: `fabric-slug-and-broad-tests` attempt-2. Round 2 is at the hard cap, and F2(b) restores parallel hubs, which is fixer work.
   - `continue --in-scope` is refused at the cap (circling.go:204), so D3's "a verb refuses" case hands on.
   - That is consistent, but the stencil should tell the arbiter to file such a ruling as a note and accept, rather than run into the refusal. Otherwise a hard-cap decision round with fixer work always hands on.

**Walkthrough list**

| Decision | Case | Purpose met? |
|---|---|---|
| D1 | two landings and one arbiter settle at `full` with default keys | Met for the defaults. Broken for a batched `hand-back` (finding 2). Cross-worktree scoping is unstated (finding 3). |
| D2 | `Decide("orch-wake", full)` gives `setting`, then the site reads `beam.orch_wake_batched` | Met. A list-valued setting key differs from the existing boolean-style setting rows, but that is workable. |
| D3 | `finalize-tiers-off-farm` F10 at round 1: rule keep, file a note, `circling continue`, `verdict: resume` | Met. At the hard cap with fixer work it hands on (finding 6). |
| D4 | Code-Review round 4 with an open BLOCKING finding | Not met: the continue is refused by the cap (finding 1). |
| D5 | `landing-lock-rerun-waste` budget-only halt | The purpose is met only if the driver can classify the cause, and the record leaves that unstated (finding 4). |
| D6 | `farm-dotnet-warm-tree` tackler hand-back with recommended option (b) | Met: one orch call. |
| D7 | moving `landlock-trial-binaries` out of `closed-area` | Met: the `profile-or-project` row does not count and the orch takes the call. |
| D8 | convergence over the archived runs, orch-settled stops per class | Met. Which worktree's `beam.halt_chase_min` applies across runs is unstated (LOW, not filed separately). |
| D9 | triage cadence fires at `full` with a bug note | Met for a single-level batch. Mixed levels are open (finding 5). |

**Tool calls**
- `grep` of the dobbyengine config, loomengine caps and hubevents fields: the context lacked the `halt_chase_min` default, the hard-cap rule for `continue`, and the hub event fields.
- `grep` of the template.yaml chase text and the circling.go and driverules.go hard-cap sites: the context lacked the chase and severe timing and the exact refusal of `continue` at the cap.
