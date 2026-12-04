```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough. I ran each decision's mechanism on one concrete case and checked the end state against the decision's own stated purpose.

**Findings**

1. **MEDIUM — D9: a mixed line cannot carry two levels.**
   - Case: the beam's dobby holds one note at `full` and one at `halts`, so D9 builds one line with two groups.
   - Evidence: `IntakeDeps.Post(ctx, line, level AutonomyLevel)` in `internal/dobbyengine/intake.go` "sends one line … stamped with level as the line's autonomy". The seam stamps one level per line.
   - The orch handles a line under the `autonomy:` value its notice carries, per role-autonomy's "Whose value applies". So it reads both groups under one level, and the purpose "the level decides what a line asks" fails for one of them.
   - Fix: post one line per verdict. Or stamp each group with its own level and change the stamp rule.

2. **MEDIUM — D7: the triage seams are prime-only and the record does not move them.**
   - Case: beam B's dobby starts.
   - Evidence: in `loop.go`, `Deps.Intake` is described as "the seams of the issue intake and the bug-note triage, which the hub wiring gives to the prime's dobby. A nil Intake.Level runs neither." Its `Notes` seam reads "every open board note labelled bug". Its `Level` reads the prime's chain.
   - D7 says triage "moves out of the prime's intake wiring", but nothing says which seams every dobby gets.
   - Fix: split a triage seam from `IntakeDeps`. It needs to:
     - read notes filtered by `parent_beam` and by each note's `triage_types` and cadence, which are four extra per-note lookups;
     - post through the dobby's own `Notice`.
   - The rest of `IntakeDeps` stays nil on beams.

3. **MEDIUM — D7/D8 with `beam.triage_wait_h`: a beam's dobby is told to read the prime's value but given no route to it.**
   - Case: the beam's owner machine differs from the prime's.
   - D6 says `triage_wait_h` "stays the prime's alone", and D8 applies the due listing in every dobby.
   - Evidence: the per-task lookup reads a worktree's files only on the machine that holds them. The key is not a per-task key, and the prime's `beam.yaml` may not be on the beam's machine.
   - Fix: either make `triage_wait_h` a per-task key like the other four, or state how a beam's dobby reads the prime's value.

4. **MEDIUM — D8: the held rule says "while its cadence stood at `off`", but the triage memory has nothing to check that against.**
   - Case: beam B's cadence is `off`. A note is filed. The cadence then changes to `batch`.
   - Today `chainBelow` relies on `TriageTick.BugNotes`, the notes that counted as bug notes at the last tick, plus `FullSince`/`FullLeft` from the prime's one level.
   - Cadence is per note, so "full-since" read as "cadence not off" has no single per-dobby value. The tick needs its covered set to judge which notes stood at `off`.
   - The step's input, one level per tick, is not what the rule needs, cadence per note per tick.
   - Fix: state that the tick records its covered notes, which replaces `BugNotes`, and drop the `FullSince`/`FullLeft` reading for cadence. Or keep those two keyed to something stated.

5. **LOW — D2: the orch's prose still maps only `unattended`.**
   - Case: a halt notice stamped `autonomy: true` before the upgrade reaches an orch running the new role text.
   - D2's alias reader is Go-only. The orch reads the notice's `autonomy:` value through role-autonomy's "Whose value applies", which today maps only `unattended`.
   - D5 rewrites that file. Unless it keeps a `true` → `halts` and `false` → `off` line, the orch misreads notices that are still in flight.
   - Fix: add that mapping to D2 or D5.

6. **LOW — D3: the "file a raddle proposal with no split perch" row at `off` says "operator", but the code does something else.**
   - Evidence: `loomengine.ApplyAutonomy` forces nothing when the level is off, so `loom.raddle.auto_approve` keeps its layered value. A hub that sets it true gets lym filing at `off`.
   - Under D4 the branch asks the table, so either the table overrides the layered key and silently changes behaviour, or the cell is wrong.
   - Fix: make the cell read "the layered `loom.raddle.auto_approve`", or state the change.

7. **LOW — D8: the count trigger's rule with mixed settings is unspecified at the edges.**
   - Case: three unlisted notes. Two are `batch` with count 10, one is `batch` with count 2.
   - "The smallest nonzero count among them" (2) sends a line that also lists the count-10 notes early.
   - That serves the purpose (they are bundled), but the rule says nothing about `immediate` notes, which have no count, or count 0 counting toward the total.
   - Fix: say which notes count toward the total: every unlisted covered note, or only `batch` ones.

**Each decision, the case used, and the result**

- **D1** (rename to `off`, `halts`, `full`; template `off`): met. The names flow through the value constants, the toggle and the launch lines.
- **D2** (hub base file and `run_settings` holding `true`, then a walk): met for config. Partly met for stamped prose (finding 5).
- **D3** (table cells against today's code): met, except the raddle row at `off` (finding 6).
- **D4** (circling accept at `full` with an open BLOCKING finding asks the table and is refused): met.
- **D5** (`RenderRoleFile` fills the placeholder at render; an overview block with a changed cell fails the test): met.
- **D6** (a note in a project under beam B resolves the four keys up the chain): met.
- **D7** (beam B's dobby starts triage): not met as wired (findings 2 and 3).
- **D8**, `immediate` case: met. The line posts on the next tick, at most one idle ceiling (a minute) later.
- **D8**, `batch` time and count cases: met.
- **D8**, held-on-`off` case: underspecified (finding 4).
- **D9** (mixed line at `full` and `halts`): not met (finding 1).
- **D10** (glossary lines): met.

**Tool calls**

1. `grep` of `LookupAutonomy` in `internal/dobbyengine/tasksetting.go`, the `Intake`/`Notice` seams in `internal/dobbyengine/loop.go`, and `beamcli`'s `Intake:` wiring: to check how a beam's dobby would get triage seams, which my context did not show.
2. `grep` of `lookupTaskSetting`'s return shape and of `IntakeDeps`' `Level`, `Notes` and `Post` fields in `internal/dobbyengine/intake.go`: to confirm the one-level stamp per post and the prime-only level read, which my context lacked.
