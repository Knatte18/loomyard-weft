---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: docs/research/area-trial-lyt.md:46
    summary: "The report says glyph-rename-format landed as a tented run, but its tented session died before taking its prompt and an unconfined session did all the work, the local gate run and the landing."
    fix: "In docs/research/area-trial-lyt.md, rewrite the section `First run, a small darn task that lands` (lines 44 to 58) to say: the tented session started at 11:07:56 UTC, loaded its skills, was read as having no process, never took its start prompt and was torn down at 11:10:59; `shuttle.tenting` had been set to false at 11:09:12, so the second start at 11:11:05 ran unconfined, and that session made the rename, its 8 of 8 local tier run at 13:50:51 and the landing at 14:14. State that this run is therefore no evidence of a tented landing, of git, of tools or of a local gate tier under the policy; keep only that the dead tented session reached the `anthropic` route. Remove the bullet `Git worked` as evidence for a tented agent, and say that the friction note (lines 55 and 56) comes from the unconfined session. In step 1 (lines 29 and 30) keep the tented start, add that the session died before its prompt, and replace `from 11:07 to 11:10 UTC` with requests at 11:07 and the start's end at 11:10. In step 6 (line 87) say the fact comes from an unconfined session. In `_lym/landing/summary.md` correct the sentence `A small rename landed from a tented agent` the same way. The evidence is in `/home/knatte/Code/lym-test-LYMHUB/_bolt/_lym/events/hub-events.jsonl` (the `config-change` lines) and in the trace files under `/home/knatte/Code/lym-test-LYMHUB/_bolt/.lym/log-archive/glyph-rename-format/`."
  - id: F2
    severity: BLOCKING
    class: design
    location: docs/research/area-trial-lyt.md:63
    summary: "Step 3 is called green and the gate-test run is said to show the gate running under tenter, but tenter refused that run's gate call before any test started, so step 3 is red."
    fix: "In docs/research/area-trial-lyt.md, rewrite the section `Gate test run` (lines 60 to 63): the tented agent of glyph-shout-test ran `lym gate test --gate darn-write ./services/api` once, and the gate refused before any test, because the start is nested in another tenter start and the `account` grant covers a token file of the trusted route `anthropic`, `.credentials.json`, with write, so lym runs no code of the worktree under it. Quote the refusal from mail 276 in `/home/knatte/Code/lym-test-LYMHUB/_bolt/.lym/creel/journal/2026-12-15.jsonl`. Say that the orch then told the agent to finish without the run, and that the two gate calls `lym gate report` lists discovered 0 tests because each reused the earlier pass of glyph-rename-format's tree (`verify-1.log` and `verify-2.log` in that run's log archive), so they ran no tier. Change the step 3 heading (line 42) to red, with the farm-gate landing as the one part seen working. Add that no local gate tier was seen running tests under the policy, and that the plan's rule stops the trial at this step, with why step 8 and the start of step 4 went on regardless. Add the refusal as the first item of the last section. In docs/research/README.md:370 replace `steps 1 to 3 and 8 are green` with steps 1 and 2 green, step 3 red and step 8 listed. In `_lym/landing/summary.md` change the title's `steps 1 to 3 and 8`, the bullet `Step 3 is green for what was read` and the clause on the third tented run to match."
  - id: F3
    severity: MEDIUM
    class: scope
    location: docs/research/area-trial-lyt.md:104
    summary: "The findings section omits faults of the tented setup that the trial's own runs hit, above all tented starts that die before their first prompt, though the plan makes each fault found a task of its own."
    fix: "In the section `Findings that ask for a decision`, add one item per fault, each worded as a fault to file as a task. (1) Tented starts fail with `the provider never became ready` because the session's process is read as gone: the records show it for glyph-rename-format's darn (11:10:59 UTC), r4-crash-hub's describe (14:20:45), glyph-shout-test's describe-review twice (14:28:43 and 14:31:52), glyph-demo-greet's darn (14:31:54) and glyph-closed-probe's darn twice (14:46:53 and 15:09:18). The sources are the trace files under `/home/knatte/Code/lym-test-LYMHUB/_bolt/.lym/log-archive/`, the `loom-halt` friction notes of the two live worktrees and mails 311 and 315 of the creel journal. (2) In glyph-demo-greet's tented session, `rm` of two files failed with `/bin/sh: bad interpreter: Permission denied` from the rm guard wrapper, and `git revert --no-commit` was refused; the source is `/home/knatte/Code/lym-test-LYMHUB/glyph-demo-greet-weft/_lym/loom/friction/Darn-Write-2.md`. Name the first fault under step 2 as well, since that step is about starting agents, and keep or change its green verdict with that fact stated. Whether a task for the first fault already exists is unverified: lyt's orch names a loomyard issue 465 for it in the hub digest."
  - id: F4
    severity: MEDIUM
    class: design
    location: docs/research/area-trial-lyt.md:107
    summary: "The report blames autonomy off and a missing answer for the idle probe, but the hub was at autonomy full and the answer was posted within a minute; it never reached the idle tented session."
    fix: "Replace the second item of the last section (lines 107 and 108) and extend lines 75 to 77. Say: the hub's autonomy was set to full at 14:12:54 UTC, before the probe was filed; the agent asked at 15:09:54 (mail 318); the orch's decision was posted at 15:10:10 (mail 320) and the relayed answer at 15:10:36 (mail 322), a further answer at 16:09:05 (mail 328), and an inject at 16:40:02 (mail 330) that expired at 16:50:03. The creel journal holds no `read` event for mails 320, 322 and 328, while mails 277 and 282 to glyph-shout-test's tented agent were read. Word the item as a fault to file: mail to an idle tented session did not wake it. State the cause as not established. Keep as a separate fact that the hub's orch held the task because an agent of another hub had filed it."
  - id: F5
    severity: MEDIUM
    class: decision
    location: docs/research/area-trial-lyt.md:72
    summary: "Steps 4 to 7 of the plan are not run, and the decision record holds no added entry or ruling that accepts this."
    fix: "Leave the `not run` sections in place and defer this finding to the run's parent. The choice is between accepting the trial as ended at step 3, with a second trial filed for steps 4 to 7, and extending this run with more sandbox tasks than the cap of six. The record needs the parent's ruling, because the board entry asks for every step and its stop rule applies only once step 3 is recorded as red."
  - id: F6
    severity: LOW
    class: design
    location: docs/research/area-trial-lyt.md:86
    summary: "Step 6 says no in-tent post ran, but glyph-shout-test's tented agent posted to its parent and read the relayed answers."
    fix: "In step 6, add that glyph-shout-test's tented agent posted mails 272 and 276, which went to `lyt:AUTONOMY`, and read the orch's relayed answers, mails 277 and 282, so a post and its answer passed through the tent by way of the autonomy module. Keep the step as not run for a direct exchange with `lyt:orch` and for the refused post to another hub's orch."
  - id: F7
    severity: LOW
    class: consistency
    location: docs/research/area-trial-lyt.md:23
    summary: "Setup counts three of six sandbox tasks used, while steps 3 and 4 use three more and call the last one the sixth."
    fix: "Replace line 23 with all six tasks: `glyph-demo-greet`, `glyph-rename-format`, `r4-crash-hub`, `glyph-shout-test`, `glyph-farm-gate` and `glyph-closed-probe`, and say the cap of six is used up."
  - id: F8
    severity: LOW
    class: scope
    location: docs/research/area-trial-lyt.md:93
    summary: "Step 8 carries no green or red verdict in its heading and does not say that the host list was mailed, which the plan asks for."
    fix: "Give the step 8 heading its verdict, `green`, and add a sentence that the list was mailed to `ten:orch` on 2026-12-15 at 17:11 UTC (mail 8462 in the loomyard hub's creel journal)."
  - id: F9
    severity: LOW
    class: scope
    location: docs/research/area-trial-lyt.md:34
    summary: "Step 2 names no record for its claims on seccomp, LYM_TENTED=1, the dobby and creel's daemon; it points only at the first session's run."
    fix: "In step 2, name for each claim what was read, such as the process chain from `ps`, the agent's environment and the process status that shows seccomp. Where the first session left no such record, take the reading again from a tented agent of lyt if one still runs, or say that the claim rests on the first session's own mail (mail 8342 in the loomyard hub's creel journal) and was not re-read. Whether glyph-closed-probe's tented agent still runs when the fix is made is unverified."
  - id: F10
    severity: LOW
    class: scope
    location: docs/research/area-trial-lyt.md:18
    summary: "The parent orch told the writer to record its two slips in the report, and the report does not hold them."
    fix: "Add a short list to the Setup section with the two slips the writer reported in mail 8342: a stray `cd` moved its shell into lyt's prime worktree, and its first status post went to `lyt:orch` as mail 219 instead of to its own parent. The parent's instruction is the answer in mail 8348 of the loomyard hub's creel journal."
---

# Review of the lyt tenter trial report

The report's form is sound: the preamble has the required fields, its commit is on `main`, the index entry opens with the status, and the README still says `shuttle.tenting` is unsupported.
Its central verdict is not sound.
I checked the report against the sandbox hub's events, creel journal, archived traces, gate report and proxy events file.
Step 3 is recorded as green, while those records show an unconfined landing and a refused gate run.

These claims held when checked:

- The agent policy and both host git policy copies are byte-identical to the shipped files.
- The proxy events file has 2018 lines, and its summary gives the table's figures.
- The farm run on Septim passed 16 of 16 tests, from a run whose agent started under tenter, and landed as `3911111`.

### [BLOCKING] The first landed run was not tented

**Location:** docs/research/area-trial-lyt.md:46
**Issue:** `shuttle.tenting` was true from 11:07:05 to 11:09:12 UTC and then false until 14:17:11.
The tented darn session of glyph-rename-format started at 11:07:56 and was torn down at 11:10:59 with its prompt never delivered.
The next start at 11:11:05 has no tenter check before it in the trace, and the proxy events file holds no tenter start between 11:10:59 and 14:17:24.
That unconfined session ran the local tier at 13:50:51 and finished the row, and the run landed at 14:14.
The report presents all of this as what a tented agent did.

### [BLOCKING] The gate-test run was refused, so step 3 is red

**Location:** docs/research/area-trial-lyt.md:63
**Issue:** The plan asks that the local gate tiers run under the same policy.
The tented agent's one gate call was refused before any test, because the policy's account grant lets worktree code write the login's token file.
The report does not mention the refusal and reads the 0 discovered tests as the gate running under tenter.
Both listed calls reused an earlier pass and ran nothing.
A reader who trusts the green verdict could turn the switch on for a real hub whose agents cannot run a gate.

### [MEDIUM] Faults of the tented setup are left out

**Location:** docs/research/area-trial-lyt.md:104
**Issue:** At least seven tented starts across five runs died before taking their first prompt, which is the kind of fault the trial exists to find.
The unconfined starts in the archived traces of r4-crash-hub and glyph-rename-format show no such failure.
The last section lists trial logistics and one unrelated command fault instead.

### [MEDIUM] The probe's idling has the wrong cause

**Location:** docs/research/area-trial-lyt.md:107
**Issue:** The hub was at autonomy full, and its orch answered the probe's question within a minute.
The answers were posted to the idle tented session and never read.
That points at mail delivery into a tent, which step 6 is about, and the report hides it behind an autonomy setting.

### [MEDIUM] Steps 4 to 7 are not run, with no ruling that accepts it

**Location:** docs/research/area-trial-lyt.md:72
**Issue:** The board entry asks for all eight steps.
The parent agreed by mail to leave steps 5 and 7 out, but the decision record holds no entry on it.
The choice is the parent's.

### [LOW] Step 6 leaves out an in-tent exchange that worked

**Location:** docs/research/area-trial-lyt.md:86
**Issue:** The tented agent of glyph-shout-test posted two questions and read both relayed answers, so the step has some evidence the report does not use.

### [LOW] The task count in Setup is stale

**Location:** docs/research/area-trial-lyt.md:23
**Issue:** Setup says three of six, and step 4 calls its task the sixth and last.

### [LOW] Step 8 has no verdict and no word on the mail

**Location:** docs/research/area-trial-lyt.md:93
**Issue:** The plan wants each step marked green or red and the list mailed.
The mail was sent, but the report does not say so.

### [LOW] Step 2 does not name its evidence

**Location:** docs/research/area-trial-lyt.md:34
**Issue:** The plan names the process chain and the environment as the evidence for a tented agent.
Step 2 gives neither, and says only that the claims were read from an earlier session's run.

### [LOW] The two slips are not recorded

**Location:** docs/research/area-trial-lyt.md:18
**Issue:** The parent orch's answer to the writer ends with an instruction to record the two slips in the report.
Neither appears.

## Rejected

- The commit field: `8fe8e7048` is a real commit on `main`, which is what the index asks for, although it is not an ancestor of this branch.
- The index entry's place and form: it sits beside the other confinement studies and follows their shape.
- The `lym reed attach --help` claim: the writer reported it from its own call, and I did not run the command because it may attach to a live hub. Only the `--json` form was run, and it prints help.
