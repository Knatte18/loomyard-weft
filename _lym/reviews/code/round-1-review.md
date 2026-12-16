---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    location: docs/research/area-trial-lyt-steps-4-7.md:107
    summary: Step 6 is called green on a parent post that lyt:AUTONOMY relayed, the same kind of exchange the first trial's report judged not a direct exchange with lyt's orch, which the plan's step 6 asks for
    fix: "In docs/research/area-trial-lyt-steps-4-7.md, either (a) change step 6's verdict to say what ran, for example `green for a post relayed by the autonomy module; a direct post to lyt's orch was not run`, in the results table row `| 6, creel | ... |`, the heading `## Step 6: creel, green` and its first bullet, and carry the same wording into the index entry's outcome line in docs/research/README.md (`steps 4 and 6 are green`) and the `**Creel: green.**` bullet of _lym/landing/summary.md; or (b) keep green and add one sentence under `## Step 6` saying why a relayed exchange satisfies the plan's in-tent post to lyt's own orch, given that the first trial's report (docs/research/area-trial-lyt.md, `## Step 6 — Creel: not run for a direct exchange`) did not count it. Leave docs/research/area-trial-lyt.md's body as it is."
  - id: F2
    severity: MEDIUM
    class: consistency
    location: docs/research/area-trial-lyt-steps-4-7.md:70
    summary: The task runs steps 4 to 7 once a tented agent's local gate tier runs, yet the report never says whether that held, and its one tented gate call ran no test
    fix: "In docs/research/area-trial-lyt-steps-4-7.md's `## Setup` list, add a bullet stating the precondition's state as the report's own evidence shows it: a tented agent's `lym gate test` call is no longer refused as a nested start, but no tented local tier was seen running a test, since the one call failed in setup on `services/api/services/api: directory not found`, so the trial ran before a tented local tier was shown running. Keep the step 4 paragraph on the gate call as it is, and keep the matching last finding."
  - id: F3
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:13
    summary: The change description says the agent reached its own hub's orch and its post to another hub's orch came back refused, while the report says the post went to lyt:AUTONOMY and the cross-hub post was accepted and came back undelivered
    fix: "Reword the `**Creel: green.**` bullet in _lym/landing/summary.md to match the report: the agent's post to its parent went to `lyt:AUTONOMY`, which relayed the orch's answer, and its post to the loomyard hub's orch was accepted and came back undelivered from `lyt:CREEL`. Apply F1's chosen verdict wording to the same bullet."
---

### [MEDIUM] Step 6 green rests on a relayed exchange the first trial did not count

**Location:** docs/research/area-trial-lyt-steps-4-7.md:107

**Issue:** The plan's step 6, as the first trial's report records it, holds an in-tent post to `lyt`'s own orch and a refused post to another hub's orch.
The first trial's report heads its step 6 `Creel: not run for a direct exchange`, because its tented agent's posts went to `lyt:AUTONOMY` and came back as relayed answers.
The new report's step 6 rests on the same kind of exchange: the post `went to lyt:AUTONOMY, which relayed lyt's orch's answer`, and the report itself notes `the exchange passed through the autonomy module rather than directly`.
It still calls the step green, in its table, its heading and the index entry, with no sentence saying why a relayed exchange now meets the plan.
The two reports judge the same evidence two ways.

### [MEDIUM] The task's precondition is not recorded, and the report's own evidence leaves it unmet

**Location:** docs/research/area-trial-lyt-steps-4-7.md:70

**Issue:** The task's Idea starts the second trial `Once a tented agent's local gate tier runs`.
The report records the agent's own gate call as not refused but running no test, failing in setup on `services/api/services/api: directory not found`, and the run's verify gate, which passed 16 of 16, runs outside the tent.
Nowhere does the report say whether the precondition held, so a reader cannot tell the trial ran before a tented local tier was seen running a test.

### [LOW] The change description overstates step 6

**Location:** _lym/landing/summary.md:13

**Issue:** The bullet says the agent reached its own hub's orch and its cross-hub post `came back refused`.
The report says the post reached `lyt:AUTONOMY`, not the orch, and that the cross-hub post `was accepted and came back undelivered from lyt:CREEL`.

## Rejected

- Naming of lym, task slugs and board tasks (`tenter-check-timeout`, `account-ledger-lock-order`) in the new report: lym is this repository's own subject, and the index and the first trial's report name slugs the same way.
- Step 6 running before step 5: the report states the shared task as the reason, and step 6 was not run past a red step.
- Turning `shuttle.tenting` off after the red step 5 to land `daily-greet`: the report counts that landing as no result of the trial and says the switch is on again.
- The edit to docs/research/area-trial-lyt.md: it touches only the preamble's outcome, as the research-preamble rule allows, and the index entry for that report carries the same addition; both index outcomes open with `open`, matching their reports' status.
- The report's code claim on `senderTented` in internal/creelengine/tenting.go matches the code: a strand sender is tented whenever the hub's switch reads on.
- The prime refusal quoted in step 5 matches `primeRefusal` in internal/shuttleengine/tenter.go.
- Step 4's six attempts plus step 6's two posts cover the plan's seven reads, writes and posts, with the worktree write as a control.
