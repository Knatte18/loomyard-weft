```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision on one concrete case, step by step, using the data each step actually receives, and checked the end state against what the decision says it is for.

Decisions walked:
- D1: a status whose current row is `Friction-Reflect`, resumed by the new binary. The stub returns Done, the run ends, and the envelope reports `skipped`. Purpose met.
- D2: a landing run whose live friction dir holds `a.md`, `b.md`, `reflection-report.md` and `reflection-covered.json`, with a `friction-&lt;ts&gt;` archive sibling. `a.md` and `b.md` reach `runs/&lt;slug&gt;/` and the mark stops a resume from copying again. Purpose met when the copy runs. The copy's place in `Call` is ambiguous, which can skip notes from runs that did not land code (finding 4).
- D3: same case. The directory under the board-level `.lym` holds `runs/&lt;slug&gt;/`. Purpose met.
- D4 (lock winner = starter): five run subdirs with notes. The step copies them to an attempt dir, starts the agent and records it; the next tick sees the report, stops the strand and deletes the covered notes. The record cannot name the strand when the record says it is written, and the unchanged note scan finds nothing in the attempt dir. Purpose not met (findings 1 and 2).
- D4 (lock winner ≠ starter): dobby B settles a reflection that dobby A started. The report is visible to B by its absolute path, but B's strand stop finds nothing and returns nil, so the strand is not stopped. B's usage-wait read fails, so the deadline stays where it was. A's older attempt directories are never removed. Purpose not met (finding 3).
- D5: the stencil is filled with the attempt dir. `{{.note_list}}` comes from the top-level scan, which skips the run subdirectories, so the agent gets no grouped notes. Purpose not met (finding 2).
- D6: Run-Shed is Done, then Close-Window runs `{lym} reed detach {task_dir}`. The `{task_dir}` placeholder is resolved as it is for `open_window_command`. On Linux the detached attach exits 0 and the attach line exits, so the window closes. A resume then reads the predicate and opens nothing. Purpose met on Linux.
- D7: no mechanism to walk. Purpose met.

Findings:

1. MEDIUM · consistency · decision-record.md D4, second bullet. The order "writes the record naming … the strand … It then starts one agent" cannot work: no strand GUID exists until the shuttle's `Start` returns. The record's own fallback ("a record that cannot be written stops the strand again, as `spawnTidy` does") implies the record is written after the start. Written after the start, a crash between the two leaves an agent running that no record names. The next tick then starts a second reflection over the same notes, which files the same issues twice. That breaks the rationale's claim that the record "keeps today's crash-safe settle", because today's `Reflect` writes its record before the spawn. Evidence: internal/dobbyengine/tidy.go:315-326 (Start, then UpdateState, then stopTidyStrand on failure); internal/frictionengine/reflect.go:165-177 (writeRecord before Shuttle.Run).

2. MEDIUM · design · decision-record.md D4 (the sentence saying `frictionengine` keeps the note scan) and D5. Both decisions rely on a run-grouped layout that the unchanged scan cannot read.
   - D3 and D4 keep notes in `runs/&lt;slug&gt;/` subdirectories, and D5's prompt groups notes by slug.
   - `scanNotes` reads only top-level `*.md` files and skips every directory.
   - Kept unchanged, it finds nothing in an attempt dir that keeps the per-slug layout, so the spec's `note_list` is empty. If the attempt dir is flattened instead, the slug grouping is lost and names collide.
   - D4's trigger, which counts run subdirectories holding notes, needs a scan that does not exist.

   Evidence: internal/frictionengine/reflect.go:225-257 (`entry.IsDir()` skipped); stencil friction-template-reflection.md `{{.friction_dir}}` and `{{.note_list}}`.

3. BLOCKING · design · decision-record.md D4 Bound ("the next tick of any dobby on the machine settles it") and the first bullet ("stops the agent's strand"). The settle steps after the strand do not work from another dobby. Walking dobby B over a record dobby A wrote:
   - B's shuttle runner is bound to B's worktree. `StopStrand` calls `FindRun` under B's anchor and misses, then falls back to `removeStrandIfPresent` on B's reed state. The strand is not tracked there, so the call returns nil and A's agent is never stopped.
   - `UsageLimitWaitWithin` fails the same way, so the deadline is never moved later.
   - A's older attempt dirs sit under A's `.lym`. B removes only its own, by the Bound.
   - If A's worktree is gone, the report path is gone too, so the run can only end at the deadline.

   Evidence: internal/beamcli/dobbyagents.go:60-103 (runner per worktree); internal/shuttleengine/stop.go:180-189 and 287-301; internal/shuttleengine/rundir.go:386-397 (run dirs are worktree-local); internal/shuttleengine/usagelimitwait.go:219-229.

4. LOW · consistency · decision-record.md D2, first sentence ("a first step, before the prime pull"). This does not place the copy in `Call`. `Call` returns early for a child that landed no code, and skips the pull when the parent branch is not the prime's branch. A copy placed just before the pull therefore never runs in either case, and those runs' halt notes are never handed on. D2's own rationale says `Land` runs for every run whose `Run-Shed` returned Done, so the copy belongs before both branches. Evidence: internal/battenshed/land.go:218-228 (early return), 243-245 (no-pull branch), 256 (pull).

Tool calls:
- One Bash call grepping `internal/battenshed/template.yaml` and `internal/shedadapters/command.go` for the `{task_dir}` placeholder and the command's working directory, to walk D6's default command. My context had not shown either.

I created no throwaway repositories.
