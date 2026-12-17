---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: docs/research/area-trial-sandboxes-round-3.md:185
    summary: "The report has the missing git policy stop blocking sbone at 20:18, but sbone's writer was refused its commit again at 20:18:58, six minutes after the operator approved the policy, because tenter found its namespaces layer missing; the report, the index, the change description and the notes all miss this."
    fix: "Four places, then one note. (1) `### Run 2`, lines 173 to 177: after the sentence on the hold lift, add that the operator had approved the policy at 20:12:49, that the fresh writer tried its commit at 20:18:56, and that it was refused at 20:18:58 with `lym tenter: namespaces was enforced when config /home/knatte/.local/state/lym/tenter-git/d681b0d4 was approved and is missing now; run tenter approve`, under the headline that the policy `is missing or not approved`. Add that sbone's orch ran a no-op start under the same policy from its own pane at 20:19:16 and it passed, and that cs's writer committed at 20:19:46 under its own approved policy. State that why the namespaces layer was missing for sbone's commit is not established. (2) Line 185: replace `It held cs from 18:36 to 20:18 and sbone from 18:29 to 20:18, under two hours each.` with text that says it held cs from 18:36 until the approval and hold lift at 20:18, and that sbone's commit was still refused after the approval; keep the backticks on the hub names. (3) In `## Findings that ask for a decision` add a finding: an approved host git policy still refused a tented commit on the one-repository hub, and the refusal's headline calls an approved policy missing or not approved; so installing and approving the policy is not shown to be enough there. File it with `lym board upsert` as its own note that names docs/research/area-trial-sandboxes-round-3.md, after a `lym board find` for an existing one, and end the finding with its slug. Add it to the body of the note `area-trial-sand-a8d11e-decisions`. (4) In docs/research/README.md lines 390 to 391 and in `_lym/landing/summary.md` say that on sbone the commit was refused after the approval too, and raise the summary's count of seven findings to the number the report then lists. Sources: the approval records under `/home/knatte/.local/state/tenter/approved` whose `dir` is tenter-git/45dd7944 (20:12:48 UTC) and tenter-git/d681b0d4 (20:12:49 UTC); the writer's session d909d25b-8516-4c98-bec4-55157eaa2ff9 under `/home/knatte/.local/state/lym/claude-tent/1/projects`; the orch's session 12d41d96-8306-4c36-971b-9f06ee8e3cbf; and the comment on `Check` in internal/tenting/tenting.go, which names a config `approved on a layer that is missing now` as a refusal of its own."
  - id: F2
    severity: MEDIUM
    class: scope
    location: docs/research/area-trial-sandboxes-round-3.md:45
    carries: F4
    summary: "The ruling on this finding is not carried out: shuttle.tenting still reads true in cs and sbone, and the report and the change description still say it was left on in all three hubs."
    fix: "Carry out the ruling, which says: `Set shuttle.tenting to false in the default layer of cs and sbone, since step 3 is red in both, and leave it on in lyt; then make the report's Setup section and _lym/landing/summary.md say that it is on in lyt only and was turned off in cs and sbone for the red step 3, in place of the text that calls leaving it on a departure from the plan. If a hub refuses the write, quote the refusal in the fixer report and do not state the switch as off there.` Run `lym config shuttle --layer default --set tenting=false` with `env -C` in each prime worktree, `/home/knatte/Code/lym-csharp-LYMHUB/lym-csharp` and `/home/knatte/Code/lym-sandbox-onerepo-LYMHUB/lym-sandbox-onerepo`; the trial wrote the switch on in both hubs with the same verb. Confirm each write in the hub's `_bolt/_lym/config/shuttle.yaml`. Then rewrite lines 45 to 47 of the report. In `_lym/landing/summary.md` change `confinement stays on in all three hubs` and the design decision that calls the switch left on a departure from the trial plan. In the body of the board note `area-trial-sand-a8d11e-decisions` change `shuttle.tenting was left on in all three hubs`."
  - id: F3
    severity: MEDIUM
    class: design
    location: docs/research/area-trial-sandboxes-round-3.md:195
    carries: F1
    summary: "The corrected cs account is right on the gate, but its 17 minutes behind a blocked fixer is wrong: the fixer started at 20:30:59, so it accounts for about 5 minutes of awake time, and its session ended on an expired login, which the report does not say."
    fix: "Line 195: replace the claim that cs-quantity-iszero sat behind a fixer session for about 17 minutes of awake time. The run stood for about 17 minutes of awake time after its commit, 10 of them in the gate's own failing build; the fixer's session was opened at 20:30:59, so it accounts for about 3 minutes before the hibernation at 20:34:20 and 2 after it. Line 136: keep the draft in the input box as the orch's account, and add what the fixer's own session shows: its gate call returned at 06:56:03 after the wake, and its next turn ended at 06:58:19 with `Login expired · Please run /login`. In the finding at lines 194 to 197 name the expired login as what the session shows stopped the fixer. The 17 minutes came from round 1's proposed fix, so this corrects that text too. Make the same correction in the body of the board note `tented-stuck-writer-no-revive`, which says the run sat behind a blocked gate fixer for about 17 minutes. Sources: the `reed: opened own window` line for gate-fixer in the trace f3e225351833a3e2 under `/home/knatte/Code/lym-csharp-LYMHUB/cs-quantity-iszero/dotnet/.lym/logs`, and the session e9a41a51-288d-475a-9c16-7e957863a54e under `/home/knatte/.local/state/lym/claude-tent/1/projects`."
  - id: F4
    severity: MEDIUM
    class: design
    location: docs/research/area-trial-sandboxes-round-3.md:175
    carries: F8
    summary: "The report says sbone's orch sent no answer but not why: it held the answer back until the operator chose between declaring tier0 and dropping the gate run, a choice the trial writer had been told at 20:18:37 to settle and did not."
    fix: "Lines 174 to 177: after `sent no answer`, add the reason the orch gave in its own pane at 20:19:25 and 20:19:55: it was holding the run until the operator chose between declaring `tier0` for the hub and dropping the gate run for this task, and would give the writer both answers at once. Add that the loomyard hub's orch had told the trial writer at 20:18:37 (mail 8799) to settle that choice as its record says, or to ask, and that the trial writer did neither. Rewrite line 177 so that the missing test tier is the reason the question stayed open, not a separate second reason. Line 196: say the writer waited on a question its orch held back for that choice. In `_lym/landing/summary.md` extend `its question to its orchestrator unanswered` in the same way. Sources: the orch's session 12d41d96-8306-4c36-971b-9f06ee8e3cbf under `/home/knatte/.claude-account1/projects/-home-knatte-Code-lym-sandbox-onerepo-LYMHUB-lym-sandbox-onerepo`, and mail 8799 in the loomyard creel journal of 2026-12-16."
  - id: F5
    severity: LOW
    class: design
    location: docs/research/area-trial-sandboxes-round-3.md:33
    carries: F11
    summary: "Setup now names two builds, but the installed lym changed more often than that, and no build is named for lyt, whose steps all ran after f1b57e31a had been replaced."
    fix: "Lines 33 to 34: list the builds in the order the hubs' Bolt commits first name them, in UTC: `f1b57e31a` at 18:09, `df8702a29` at 18:27, `9c6db8109` at 18:38, `9637292a3` at 19:25 and `bb0b3edff` at 20:29, with `8c88345d9` and then `f42e5fb54` on disk around the hand-over at 20:18. Say that lyt's steps, from 19:21 to 19:46, ran under `9c6db8109` and `9637292a3` or a build between them, and none under `f1b57e31a`; which build each single step used is not established. Keep the preamble's `commit` field. Sources: `git log` of each hub's `_bolt` for the subjects `lym: seed stencils` and `lym: reconcile hub-wide config for build`, and sbone's orch session 12d41d96-8306-4c36-971b-9f06ee8e3cbf, whose `go version -m` at 20:19:06 printed f42e5fb542b4."
prior:
  - id: F1
    status: open
    answer: "The gate, hibernation and heading corrections are made and agree with the gate run records; the time the fixer is blamed for is still wrong."
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: open
    answer: "The arbiter's ruling orders the switch off in cs and sbone; neither hub's shuttle.yaml nor the report has changed."
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: open
    answer: "The unanswered question is now named; the reason it went unanswered is not."
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: open
    answer: "The newer build is named for cs and sbone; lyt's builds are not."
---

# Review, round 2

The fixes of round 1 hold against the records for the gate runs, the hold times, the landing deploy, the drift capture and the tented traces.
One thing the trial saw is still missing from the report, and it bears on the decision the report asks for.

### [BLOCKING] An approved git policy still refused sbone's commit

**Location:** docs/research/area-trial-sandboxes-round-3.md:185
**Issue:** The report treats the missing host git policy as the whole cause and the approval as its end.
The approval records carry 20:12:48 UTC for `cs` and 20:12:49 UTC for `sbone`.
`sbone`'s fresh writer ran `git commit` at 20:18:56, and it was refused at 20:18:58:
`lym tenter: namespaces was enforced when config /home/knatte/.local/state/lym/tenter-git/d681b0d4 was approved and is missing now; run tenter approve`.
The directory and its `grants.yaml` had been in place since 19:22.
The writer read the message as a missing config file; it names a missing layer.
`sbone`'s orch ran a no-op start under the same policy 18 seconds later, and it passed.
I did not find why the layer was missing.
A reader of the report would conclude that installing and approving the policy is enough on a one-repository hub, and the trial's own evidence is against that.

### [MEDIUM] The ruling on `shuttle.tenting` is not carried out

**Location:** docs/research/area-trial-sandboxes-round-3.md:45
**Issue:** `_bolt/_lym/config/shuttle.yaml` read `tenting: true` in both `cs` and `sbone` at 07:23 UTC, and neither hub's events hold a later change of the switch.
The report's Setup, the change description and the decisions note still say it was left on.
The ruling's premise holds: step 3 is red in both hubs.

### [MEDIUM] The fixer did not hold `cs` for 17 minutes

**Location:** docs/research/area-trial-sandboxes-round-3.md:195
**Issue:** The 17 minutes run from the writer's commit at 20:19:46 and include the gate's own ten-minute build, before any fixer existed.
The fixer's window opened at 20:30:59.
Its session ends at 06:58:19 with an expired login, two minutes after the machine woke, which the report does not mention.

### [MEDIUM] Why `sbone`'s question went unanswered

**Location:** docs/research/area-trial-sandboxes-round-3.md:175
**Issue:** The orch did not overlook the question.
It told the operator in its pane that it was holding the run until the operator chose how to handle the missing test tier.
The loomyard hub's orch had already passed that choice to the trial writer, in the mail that announced the approval.

### [LOW] The builds the runs used

**Location:** docs/research/area-trial-sandboxes-round-3.md:33
**Issue:** The hubs' Bolt commits name `df8702a29`, `9c6db8109`, `9637292a3` and `bb0b3edff` beside the two builds Setup gives.
`lyt`'s first step began at 19:21, when `f1b57e31a` was no longer the installed build.

## Rejected

- The `done` times of the two cost runs are 9 to 13 seconds later than the end of Finalize in the traces.
  The difference between the runs stays about the same, and the report already calls it a reading and not a measured cost.
- The gap between the 25 s start check the report quotes and the 34 to 43 s in the traces:
  the report gives it as one reading, and the step table's `most of a minute` fits the traces.
