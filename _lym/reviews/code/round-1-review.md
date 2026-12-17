---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: docs/research/area-trial-sandboxes-round-3.md:110
    summary: "The report says cs's gate verify 'did not finish' and sat for 10 h 39 min; the gate did finish, red: its tented `dotnet build` ran 600.7 s and exited 1 with 0 errors, and 10 h 22 min of the wait was the machine hibernating."
    fix: "In `### Two runs: red at the commit` of the cs section, replace the sentence at line 110 and the gate fixer sentence after it with what the records show. (1) After the commit at 20:19:46 the verify gate ran `dotnet build LymCsharp.sln -m` under tenter from 20:20:23 to 20:30:24; it ended `Build FAILED`, 0 warnings, 0 errors, exit 1, `Time Elapsed 00:10:00.35`, and tier0 was blocked by it. (2) The gate fixer's own gate call started the same build at 20:31:12. (3) The machine hibernated from 20:34:20 to 06:56:02, and that second build was recorded abandoned after 204.8 s of awake time. (4) The run was read at 06:58, 10 h 39 min after the commit, of which 10 h 22 min was hibernation. Keep the fixer's blocked input box as the orch's account. Change the cs step 3 row (line 23) to end `; after the operator's approval the writer committed, and the gate verify then failed, red, on a tented dotnet build`. Change the heading at line 104 to `Two runs: red at the commit and at the gate`. In the finding at lines 157 to 159 say that the run's own gate failed the same way, so a .NET hub with tenting on cannot pass a gate either; keep the NuGet cause marked as the orch's reading, not proven. In the finding at lines 160 to 161 replace `for over ten hours` with the awake time, about 17 minutes. Make the same corrections in `_lym/landing/summary.md`, whose `its verification then stalled behind a blocked fixer session` repeats the error. Sources: `/home/knatte/Code/lym-csharp-LYMHUB/_bolt/.lym/gate/runs/20261216T203024Z-build-731411.json` and `.log`, `20261217T065602Z-build-616.json` in the same directory, and `journalctl -k` for the hibernation."
  - id: F2
    severity: BLOCKING
    class: design
    location: docs/research/area-trial-sandboxes-round-3.md:155
    summary: "'Two hubs lost more than ten hours to it' is false: the missing git policy held cs for 1 h 42 min and sbone for about 1 h 49 min, and the section gives CET times (19:36, 20:22) as UTC and names the wrong orch as the one who copied the policy."
    fix: "Line 155: replace the sentence with `It held cs from 18:36 to 20:18 and sbone from 18:29 to 20:18, under two hours each.` Line 108: the policy was copied to `tenter-git/45dd7944` at 18:36 UTC (19:36 CET), by the loomyard hub's orch and not by cs's; cs's orch held the run at 18:37:10. Line 109: replace `approved it later` with `approved it, and both holds were lifted at 20:18`. Line 145: the policy was copied to `tenter-git/d681b0d4` at 19:22 UTC (20:22 CET), also by the loomyard hub's orch. Line 99's 19:10:39 looks like the same slip, since cs's Preflight ran at 18:10:39 UTC; I did not find the 25 s check in a log, so confirm its zone or drop the time. In `_lym/landing/summary.md` replace `and cost over ten hours` with `and held each hub for under two hours`. Sources: the hold and hold-lift lines in each hub's `_bolt/_lym/events/hub-events.jsonl`, the directory times of `~/.local/state/lym/tenter-git` (local time), and loomyard creel mails 8727 and 8749, in which ly:orch says it copied cs's policy and that sbone's is now in place, copied the same way."
  - id: F3
    severity: MEDIUM
    class: design
    location: docs/research/area-trial-sandboxes-round-3.md:67
    summary: "The report says it is not shown whether lyt's landing deploy ran; the records show it did not, because the writer cleared `landing.deploy` at 19:33:48, before the Land row read it at 19:34."
    fix: "Replace the body of `### Landing with its deploy: not shown` (lines 67 to 68) with: `landing.deploy` was set at 19:21:46 and cleared at 19:33:48, when the inner run was done; the Land row, which reads the key and runs the deploy, started at 19:34:14 and ended at 19:34:32, so it found the key empty and ran no deploy. This is the writer's slip, and the step is not run. Rename the heading to `Landing with its deploy: not run`, change `not shown` to `not run, the key was cleared too early` in the lyt step 5 row (line 19), and say in line 46 that the key was cleared before the landing read it. Adjust line 174 and the sentence `A landing with its deploy under confinement was not shown.` in `_lym/landing/summary.md` to match. Sources: the `landing.deploy` lines in lyt's `_bolt/_lym/events/hub-events.jsonl`; commit 25aac7e and the 20:34 CET traces under `/home/knatte/Code/lym-test-LYMHUB/lym-test-weft/.lym/logs`, which hold no `battencli: deploy starting` line, while the second trial's landing of `daily-greet` logged one; `Landing` in `internal/battencli/land.go`, which loads the config when the row runs."
  - id: F4
    severity: MEDIUM
    class: decision
    location: docs/research/area-trial-sandboxes-round-3.md:43
    summary: "The board entry keeps `shuttle.tenting` on only 'unless a step is red'; step 3 is red on cs and sbone, yet the switch was left on in both, which the change description puts down to the hub orchestrator's word with no recorded entry."
    fix: "Leave the switch as it stands and defer this finding to the run's parent. The parent chooses between ruling that the switch stays on in cs and sbone despite the red step 3, and having `shuttle.tenting` set to false in both. The parent's mails 8778 and 8830 cover how the unfinished steps are reported and do not mention the switch, so no record settles it. The wrong reason the report gives is F5's to correct."
  - id: F5
    severity: MEDIUM
    class: consistency
    location: docs/research/area-trial-sandboxes-round-3.md:44
    summary: "Setup says cs and sbone 'have no step shown red by a tented agent's own measurement', against the table's two red step 3 rows; several rows give no green or red, and the not-run list omits sbone's missing half of step 1."
    fix: "Lines 44 to 45: replace the sentence and its `a reader who counts` clause with `Step 3 is red in cs and sbone. The plan turns the switch off at a red step, so leaving it on there departs from the plan.` In the table give each row the verdict the plan asks for, or `not run`: cs step 1 (line 21) `not green: only the tented half was seen, the switch was turned on before any unconfined task ran`; split the sbone row for steps 1 and 2 (line 25) into step 1, with the same wording as cs step 1, and step 2, green; sbone step 3 (line 26) `red at the commit in run 2; run 1 finished but changed nothing`. Under `### Run 2` add that step 4's attempts ran inside run 2 before its commit was refused, so step 4 did not follow a red step. In line 172 add `sbone` step 1's tenting-off half. In `_lym/landing/summary.md` replace the design decision that the steps are `reported as unfinished, not red`, since the report calls step 3 red."
  - id: F6
    severity: MEDIUM
    class: design
    location: docs/research/area-trial-sandboxes-round-3.md:96
    summary: "The cs drift capture account is wrong on three points: the run did not go on 'by itself', the start passed on the fourth round and not the third, and the report omits both the diagnosed cause and that the failed capture was passed only by deferring drift."
    fix: "Line 96: state that three rounds of two starts each, at 18:12, 18:14 and 18:17, recorded no start within 30 s. Line 98: replace `and the run then went on by itself` with `the loomyard hub's orch resumed the run at 18:28:49, and that fourth round's capture started after 57 s`. After line 99 add the cause cs's orch gave: the tenter start check walks the loose objects of the records store, 5196 files in `lym-csharp-weft/.git/objects`, filed as Knatte18/loomyard#479; the parent's mail 8717 asked for it to be recorded. After line 100 add that the run passed the failed capture at 18:35 only because cs's orch ran `lym drift defer` on the operator's word, so the trial captured no baseline. Line 158: change `third round` to `fourth round` and add the loose-object cause. Line 164: the heading says every caller but the run's own orch is refused, while line 97 also allows the operator's shell; add the operator's shell. Sources: the `Drift-Baseline` and `Drift-Await` rows of the run's `status.json`, cs's `hub-events.jsonl`, and cs creel mails 61, 63 and 68."
  - id: F7
    severity: MEDIUM
    class: design
    location: docs/research/area-trial-sandboxes-round-3.md:128
    summary: "Evidence the report calls missing is on disk: sb-greet-shout's archived traces do hold tented starts, cs's task traces hold them too, and lyt's verify gate ran a local tier with tenting on, passing 21 and 27 tests."
    fix: "Line 128: replace the claim that the archive carries no tented marker with `its archived traces hold starts with LYM_TENTED=1 and the tenter start checks of this run`; five traces under `/home/knatte/Code/lym-sandbox-onerepo-LYMHUB/_bolt/.lym/log-archive/sb-greet-shout/20261216T182455Z/trace` hold them, the first from 18:18:19. Lines 89 to 90 and the cs step 1 row: the cs writer is attributable, since the traces of `cs-quantity-iszero` under `/home/knatte/Code/lym-csharp-LYMHUB/cs-quantity-iszero-weft/dotnet/.lym/logs` also hold LYM_TENTED=1 and its `git commit` was refused by the tent's git policy; say the tented half was seen on cs. Line 173: replace the bullet with the fact that lyt's verify gate passed its tenter start check and then ran tier0 on this machine with tenting on, 21 of 21 tests for `lyt3-daily-farewell` at 19:26 and 27 of 27 for `lyt3-cost-tent-on` at 19:36, and add this to the lyt section, since it is the part of the first trial's red step 3 that was open; keep as not shown only a tier run that a tented agent called itself. Sources: `20261216T192607Z-tier0-59344.json` and `20261216T193607Z-tier0-182275.log` in lyt's `_bolt/.lym/gate/runs`, and the traces of the same process ids in lyt's log archive."
  - id: F8
    severity: MEDIUM
    class: design
    location: docs/research/area-trial-sandboxes-round-3.md:146
    summary: "The report calls sbone's writer stalled and idle with no output after the approval; the records show it asked its orch whether the policy was approved, the orch read the question and never answered, and the machine hibernated 15 minutes later."
    fix: "Replace lines 146 to 147 with: when the hold was lifted at 20:18:29 the run's clean check failed at once on the uncommitted files and the run halted at Darn-Write; the writer asked its orch at 20:19:02 to say when the policy was approved (sbone mail 27); the orch read it, marked its own approval note done at 20:19:22 and sent no answer; the machine hibernated at 20:34:20, and the question was still open at 06:56. Keep the second reason, and state it: sbone declares no test tier, so the gate run the task asked for could not run. Lines 160 to 161: for `sb-closed-reach` name the unanswered question as the cause in place of an idle writer with no output. In `_lym/landing/summary.md` change `sbone's writer stayed uncommitted` to name the unanswered question. Sources: `/home/knatte/Code/lym-sandbox-onerepo-LYMHUB/_bolt/.lym/creel/journal/2026-12-16.jsonl` and `2026-12-17.jsonl`, and the run's `status.json`."
  - id: F9
    severity: MEDIUM
    class: scope
    location: docs/research/area-trial-sandboxes-round-3.md:150
    summary: "The board entry asks for one note per finding; the report lists seven findings, but only five have a note, with none for the stale drift config or the task profile a writer cannot set, and the change description counts five findings."
    fix: "File two notes with `lym board upsert`, one for the drift config left holding `{skip_file}` after a reinterpretation (line 166) and one for a trial writer that cannot set a task's profile (line 167), each naming `docs/research/area-trial-sandboxes-round-3.md`; first search the board with `lym board find` and, where an earlier trial's note already covers the finding, name that note instead of filing a new one. In the report, end each finding with the slug of its note, as the second trial's `Filed as` lines do: `tenting-git-policy-missing`, `tenting-dotnet-nuget-denied`, `tented-stuck-writer-no-revive`, `dup-shortname-refusal-no-verb`, `drift-defer-parent-only`. Correct the `over ten hours` text in the bodies of the notes `tenting-git-policy-missing` and `tented-stuck-writer-no-revive` to the times in F1 and F2. In `_lym/landing/summary.md` change `five findings` to the number the report then lists."
  - id: F10
    severity: LOW
    class: consistency
    location: docs/research/README.md:390
    summary: "The index entry says 'no step past the commit finished' on cs and sbone, while the report has sbone's step 4 green, and the entry leaves out that cs's tented build failed its gate."
    fix: "Replace line 390 with: `while on cs and sbone step 3 is red, since no tented writer could commit until the operator approved the hub's host git policy and a tented dotnet build then failed the gate on cs; step 4 is green on sbone, and step 5 ran on neither.` Put the hub names in backticks as the entry's other lines do, and keep each line under 120 characters of text."
  - id: F11
    severity: LOW
    class: design
    location: docs/research/area-trial-sandboxes-round-3.md:32
    summary: "Setup names one build, f1b57e31a, for the whole trial, but the cs and sbone runs were handed over to a newer build, 8c88345d9, when their holds were lifted at 20:18."
    fix: "Extend line 32: `The installed lym was built from the repository at f1b57e31a when the trial began; by 20:18 a newer build, 8c88345d9, was installed, and the cs and sbone runs went on under it.` Keep the preamble's `commit` field, which names the commit the trial started against. Source: the `handing the run over to a fresh driver of the on-disk build 8c88345d9211` line in sbone's `drive-report-20261216-211830-933f.md` under `sb-closed-reach-weft/_lym/shed/sb-closed-reach/drive-reports`. When the newer build was installed is not established."
---

# Review: third tenter trial report, round 1

I checked the report against the three sandbox hubs' own records: event records, creel journals, run status files, gate run records, traces and the kernel log.
The preamble and index entry keep `PATTERN-research-preamble`'s shape.
The `lyt` pause, restart and cost figures agree with the records.
The `cs` and `sbone` results do not, and two of the errors change what a reader would decide before turning `shuttle.tenting` on.

### [BLOCKING] cs's gate verify failed, it did not hang

**Location:** docs/research/area-trial-sandboxes-round-3.md:110
**Issue:** The report's main `cs` result is wrong.
The verify gate ran the tented `dotnet build` for 600.7 s and it failed, exit 1, with no error shown.
That is the same shape as the drift capture's failure, so the .NET fault also blocks the gate.
The parent's mail 8725 had asked for `cs` to be marked red if the run's own gate hit it.
The 10 h 39 min is correct as clock time from the commit to the reading, but the machine hibernated from 20:34:20 to 06:56:02 UTC.
The run was awake for about 17 minutes of it.

### [BLOCKING] The commit refusal did not cost ten hours

**Location:** docs/research/area-trial-sandboxes-round-3.md:155
**Issue:** The refusal began at 18:36 on `cs` and by 18:29 on `sbone`, and both holds were lifted at 20:18 UTC.
The ten hours are the hibernation after the approval.
The report's 19:36 and 20:22 are CET values, though it says times are UTC unless marked.
Read as UTC, the second falls after the approval it should precede.
The policies were copied by the loomyard hub's orch, not by the sandbox hubs' orchs.

### [MEDIUM] lyt's deploy did not run because the key was cleared first

**Location:** docs/research/area-trial-sandboxes-round-3.md:67
**Issue:** `landing.deploy` was emptied 26 s before the Land row started, and that row loads the config when it runs.
No deploy log line exists for this landing, while the second trial's landing has one.
The report presents a known outcome, caused by the writer's order of steps, as an open question.

### [MEDIUM] Tenting left on with a red step

**Location:** docs/research/area-trial-sandboxes-round-3.md:43
**Issue:** The board entry keeps the switch on only when no step is red.
The change description attributes the departure to the hub's orchestrator, and the decision record holds no entry for it.
This is an unrecorded parent correction, so it goes to the parent and the fixer reverts nothing.

### [MEDIUM] Setup, table and not-run list disagree

**Location:** docs/research/area-trial-sandboxes-round-3.md:44
**Issue:** Setup denies a red step that the table states twice.
The plan asks for green or red per step, and the step 1 rows give neither.
`sbone`'s unconfined half of step 1 is in the table as not run but missing from the closing list.
Step 4 on `sbone` reads as if it ran after a red step 3, although both came from one run and the attempts came first.

### [MEDIUM] The drift capture account is wrong and lacks its cause

**Location:** docs/research/area-trial-sandboxes-round-3.md:96
**Issue:** The loomyard hub's orch resumed the run, so it did not go on by itself.
The section's own text gives three failed rounds, so the pass came on the fourth, against the finding's `third round`.
The loose-object cause and its issue number were sent to the writer and left out.
The report also never says that the failed capture was passed by deferring drift.

### [MEDIUM] Tented runs and a tented gate tier are on record

**Location:** docs/research/area-trial-sandboxes-round-3.md:128
**Issue:** The claim that `sb-greet-shout`'s traces carry no tented marker is false.
The `lyt` verify gate ran its local tier twice with tenting on and passed.
The first trial's step 3 was red on that point, so the report understates a result the trial was meant to check.

### [MEDIUM] sbone's writer was waiting for an answer

**Location:** docs/research/area-trial-sandboxes-round-3.md:146
**Issue:** The writer posted a marked question after the hold was lifted, and its orch read it without replying.
The finding that a stuck tented writer is not recovered therefore rests on a wrong cause for this run.

### [MEDIUM] Two findings have no board note

**Location:** docs/research/area-trial-sandboxes-round-3.md:150
**Issue:** Five notes and one summary note were filed at 07:05 UTC on 2026-12-17.
The stale drift config and the profile limit have none, and the report names no note, so a reader cannot follow a finding to the board.
Two note bodies repeat the ten-hour figure.

### [LOW] The index entry overstates what did not finish

**Location:** docs/research/README.md:390
**Issue:** `sbone`'s step 4 is green in the report, so the entry's closing clause is wrong for `sbone`.

### [LOW] The build changed during the trial

**Location:** docs/research/area-trial-sandboxes-round-3.md:32
**Issue:** The second half of the `cs` and `sbone` runs used a newer `lym` than the one Setup names.

## Rejected

- `did not recur` for the second trial's refused orch start: `lyt`'s restart brought the orch up and the run was taken up again, so the claim holds.
- Run 1's `about 7 minutes`: the run was released at 18:17:51 and its entry removed at 18:24:54, which agrees.
- The 6 min 36 s and 5 min 18 s cost readings: they follow from the table's times, and the report already says one run each measures no cost.
- The `two-way` door and the `docs` blast radius: the diff changes two documents and nothing another binary reads.
