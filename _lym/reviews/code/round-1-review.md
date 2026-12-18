---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-scope
    location: internal/boardcli/intakestart.go:76
    summary: The flood threshold counts only waiting issues not yet named, not the untrusted open issues the Goal names, so a flood that arrives at 20 or fewer per interval, or grows after some were named, is never capped and costs a notice and an agent start each interval.
    fix: "In `intakeStart`, collect `untrustedOpen`, the numbers of every listed issue no entry records that reads untrusted, in listing order: each `waiting` number plus each left-out issue whose `read.Untrusted` is set. Test `len(untrustedOpen) > intakeagent.FloodThreshold` for the flood. In the flood output set `\"waiting\"` to `untrustedOpen[:intakeagent.WaitingNamedFirst]` and `\"waiting_summary\"` to `intakeagent.WaitingSummary(untrustedOpen)`. Keep the non-flood outputs as they are. Then drop the clause that left-out issues do not count from the `intakeStart` doc comment (`Issues it leaves out do not count toward that threshold.`), from `internal/boardcli/doc.go` (`left-out issues do not count`), and from the command help in `internal/boardcli/intake.go` (`left-out ones not counted`), and say instead that every untrusted open issue counts. In `TestIntakeStart_FloodOfWaitingIssuesStartsNoAgent` (`internal/boardcli/intake_test.go`), change the second case to match: 21 untrusted issues with #21 named must still be a flood. Add a no-flood row whose untrusted open issues number 20 in total, named ones included, for example after closing one. Also reword the Design decisions bullet in `_lym/landing/summary.md` that calls a trickle never a flood. The module needs no change, since its flood path never reads `Waiting` into memory."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/intakeagent/agent.go#Prompt
    summary: The Goal asks that waiting issues be named by count and first numbers only, and its Seen names the agent's start as where every waiting number appears, but `Prompt` still writes one `- #N` line per untrusted issue, up to 20.
    fix: "In `Prompt`, write the per-issue `- #N` lines for the trusted issues of `in.Issues` only. Name the untrusted ones on one line through `WaitingSummary`, for example `- waiting for the operator's vetting: <summary>`, and leave that line out when there are none. Keep `StartRequest.Issues` and the record unchanged, since `Record.Waiting` and the verdicts read them. In `contracts/stencils/beam/beam-template-intake.md`, change line 5's description of `{{.issues}}` to match. Drop the step at line 62 that has the agent write a `waiting` line per issue, since `readIntakeOutcomes` passes over `waiting` outcomes. Unverified: whether any agent-side test pins the prompt's per-issue lines; grep `internal/intakeagent/agent_test.go` for `- #` before you edit."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:571
    summary: The overview's new sentence says lines and listings never name waiting issues as a whole list, but below the threshold `lym board intake start` still prints every waiting issue under `"waiting"` and every left-out issue under `"left_out"`, `intake list --full` prints every waiting issue, and the dobby line's `started at … over` names every listed issue.
    fix: "Reword docs/overview.md:571 so it holds as the code stands. For example: `The lines to the orch name waiting issues by count and first numbers; a flood's listing prints only the first of them.` Drop `and listings` and `never as a whole list`."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/intake.go:214
    summary: "The not-OK return skips the cache update that clears `Intake.Flood`. A start refused after a no-flood listing (a live intake strand refused inside `intakeagent.Start`) leaves the flood marked. A flood that follows is then taken as already named and never mailed, which breaks the rule that a flood is named once until a listing finds none."
    fix: "In `runIntake`'s `!listing.OK` branch, clear the flood mark when the refusal carries a listing. Such a refusal comes from `startRefused`, which always prints `left_out`, so `listing.LeftOut != nil`. Before the `len(listing.Waiting) == 0` check, add `if listing.LeftOut != nil { if err := m.updateCache(func(c *cache) { c.Intake.Flood = false }); err != nil { return false, errors.Join(failure, err) } }`. Add a row to the flood ticks of `TestModule_CarriesTheBoardPathAtFull`: a flood, then a refused start with trusted issues (`startFails`), then a flood that must be mailed again."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/autonomy/autonomy-kind-intake.md:7
    summary: The stencil still tells the orch to give the operator an issue's number, but intake lines now name more than five waiting issues by count and the first five numbers only. The issues past those five are remembered as named, so the orch never hears their numbers and the stencil gives it no step for them.
    fix: "After line 7 of `contracts/stencils/autonomy/autonomy-kind-intake.md`, add a sentence: when the line gives a count with the first numbers, tell the operator the count and the numbers it names, and that the rest stand open on GitHub for the operator to find among the issues outside accounts opened."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:2716
    summary: The overview's Autonomy section still says the module mails the orch each new waiting issue once. It omits the flood, which mails one line and starts no agent until no listing finds a flood.
    fix: "Append to docs/overview.md:2716 a clause matching the line at :1145: `, and once a flood of such issues, which starts no agent until it is gone`."
---

### [BLOCKING] The flood threshold counts only issues not yet named

**Location:** internal/boardcli/intakestart.go:76

**Issue:** The Goal's Idea says: "Above a threshold of untrusted open issues, skip the agent start and post one line to the orch, so a flood costs one notice and no agent run."
`intakeStart` first removes every issue in `leave.NamedWaiting` that reads untrusted (line 64), then tests `len(waiting) > intakeagent.FloodThreshold`.
The autonomy timer passes every issue it has already named in its payload (`internal/autonomyengine/intake.go:206`), so the count only covers issues that arrived since the last interval.
Two cases settle the focus question against the change.
Fifteen outside issues an hour never trip the cap: each hour mails a waiting line, adds 15 to `Intake.Waiting`, and starts the agent over any trusted issue.
Ten issues named earlier plus fifteen new gives 25 untrusted open issues and no flood.
`Intake.Waiting`, the `named_waiting` payload and the `left_out` output then grow with the flood, without bound.
The change description gives this reading as a design decision, but the record holds no `Added after Discussion` entry or ruling for it.

### [MEDIUM] The agent's start prompt still lists each waiting issue

**Location:** internal/intakeagent/agent.go#Prompt

**Issue:** The Seen names the agent's start as the place where every waiting issue's number appears, and the first Idea bullet asks to name waiting issues by count and first few numbers only.
`Prompt` writes `- #%d` for every entry of `in.Issues`, and `intakeStart` puts every untrusted issue into that list (intakestart.go:68).
The prompt therefore still names up to 20 waiting issues one by one.
The change description says so under Design decisions; no entry in the record licenses it.

### [MEDIUM] The overview claims no listing names the whole list

**Location:** docs/overview.md:571

**Issue:** "Lines and listings name waiting issues by count and first numbers, never as a whole list."
Below the threshold, `intakeStart` prints `"waiting"` in full (intakestart.go:82, :118) and `"left_out"` in full.
`intake list --full` prints every waiting issue.
The dobby line names every listed issue through `record.Numbers()` (dobbyengine/intake.go:247).
The sentence is false for the listings.

### [LOW] A refused start leaves the flood marked as named

**Location:** internal/autonomyengine/intake.go:214

**Issue:** `c.Intake.Flood = c.Intake.Flood && listing.Flood` runs only on the OK path.
`intakeagent.Start` refuses a live strand after the listing (agent.go:69-84), and that refusal reaches `runIntake` as `!listing.OK` with the listing's fields.
That listing found no flood, but the mark stays set.
The next flood therefore goes unmailed.

### [LOW] The intake kind stencil has no step for issues named only by count

**Location:** contracts/stencils/autonomy/autonomy-kind-intake.md:7

**Issue:** The stencil still reads "Tell the operator its number, and import it with `lym board intake import` only once the operator says it is vetted".
With more than five waiting issues, the waiting line and the dobby clause name the count and the first five numbers.
`mailWaiting` remembers all of them as named, so the timer never brings the later ones up again.
The stencil does not tell the orch how to report those.

### [LOW] The overview's Autonomy section omits the flood line

**Location:** docs/overview.md:2716

**Issue:** "A listing that started no agent owes triage its line, and the module mails the orch each new waiting issue once."
`internal/autonomyengine/doc.go` and overview line 1145 were updated for the flood; this section was not.

## Rejected

- The commit message's "Waiting issues are named by count and first numbers" overclaim (part of the affected-set lens's finding 1): commit messages cannot be amended in this run, and F3 corrects the repository text that carries the same claim.
- `docs/overview.md:559` "triages every open issue" (affected-set lens, noted as half holding): the flood sentence at :571 qualifies it in the same entry, and the rule it states is unchanged outside a flood.
- No test pins `WaitingSummary` at exactly five against six: by the test-economy rule a single boundary that never broke and guards nothing critical needs no test of its own, and the 20/21 rows already drive the over-five path.
- `ReadOpenIssues` skipping comments of untrusted-author issues: both callers, `intakeStart` and `strandListing`, use only the number and the trust verdict of an untrusted read, so no reader loses anything; the change traces to the Seen's API-call cost.
- Merge danger `two-way`: the diff adds a `flood` key to the module's never-tracked cache and two output keys, and an older binary ignores both; no record or board format another binary depends on changes meaning.
