---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: contracts/stencils/beam/beam-template-triage-agent.md:57
    summary: The stencil settles a refusal for a parked note or one carrying depends_on as waits, where D4 settles only the gone and outsider_text refusals and escalates every other refused write.
    fix: "In `contracts/stencils/beam/beam-template-triage-agent.md`, under `## Refusals you settle yourself`, reduce the second bullet to the outsider_text refusal alone, so it reads: - A note the board refuses because it carries `outsider_text`: leave it out of the bundle and report it `waits`. Add one line after the bullets, reading: A refusal because a note is parked or carries `depends_on` is one to escalate, whatever way forward it names. Keep `Any other refusal is one to escalate.` and the escalation bullet `A write you need is refused, other than the two refusals above.`, which then reads true. The guard's own way-forward text in `internal/boardengine/triageguard.go#judgeTriageCreate` stays as it is, since the guard belongs to the first part."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/triageagent.go#postTriageHandOn
    summary: A hand-on that posts but whose state update then fails keeps HandOn set, so the next tick posts the same line to the orch again and records a second triage event.
    fix: "Add a daemon field in `internal/dobbyengine/loop.go`'s `daemon` struct, `triageHandOnPosted string`, holding the strand GUID whose hand-on line has posted. In `postTriageHandOn`, skip the render and `Triage.Post` when `d.triageHandOnPosted == agent.StrandGUID`, and go straight to the `UpdateState` that marks the notes and clears `TriageAgent`. Set `d.triageHandOnPosted = agent.StrandGUID` right after a successful `Post`, and clear it once the `UpdateState` succeeds. A restarted dobby loses the field and may post once more, which is acceptable. `loop.go` stands at 999 lines, so the field must replace a line or `triageAgentFailures` must move with it into `triageagent.go`'s state. Unverified: that no other struct holds per-agent memory that fits better."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/triageagent.go#startTriageAgent
    summary: A leftover triage.json that does not decode makes StartTriageRecord fail before it launches, so every later start fails and only removing the file by hand ends that.
    fix: "In `startTriageAgent`, before the `boardengine.StartTriageRecord` call, call `boardengine.RemoveTriageRecord(d.geom.TriageRecord)` and return its error. This is safe because `postTriage` reaches a start only while the state record holds no `TriageAgent`, so no record stands for a live agent of this dobby. It clears a leftover record of a crashed or reverted dobby, and one that does not decode. `UpdateJSON` refusing a record that does not decode is in `internal/state/state.go#UpdateJSON`."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/reportcli/digest.go:54
    summary: The help text and flag usage of `lym report digest --important` still list the deciding callers without the triage agent, which the diff adds to them.
    fix: "In `internal/reportcli/digest.go`, change the `--important` help text at lines 54-57 to read `the calls of the operator, the orch, the arbiter, the tackler, the piecer and the triage agent, and the agents that settle stops alone`. Make the same change to the `BoolVar` usage string at line 127."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/triageagent_test.go#TestTriageAgent
    summary: No test covers the start's failure path where the state write fails after the agent launched. Its cleanup stops the strand and removes the triage record, which keeps an untracked agent from writing to the board.
    fix: "Add a field to `triageAgentShuttleFake`, `afterStart func()`, which `StartNamed` calls after a successful start. In `AFailedStartPostsTheLineAsToday`, or a sibling subtest, set it to replace `h.d.geom.StatePath` with a directory (`os.Remove` then `os.Mkdir` on that literal field), so `UpdateState` fails. Then assert `f.shuttle.stopped` equals `[strand-1]`, `recordListing` returns nil, and one triage line was posted. Unverified: that the test fails once the `endTriageAgent` call in `startTriageAgent`'s failure branch is removed, and that the later `ReadState` calls in the same tick do not abort the test first."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:77
    summary: The blast radius `dobby` names less than the diff can break. The diff also changes the orch's triage and Releasing-notes rules in its role texts, and which board writes the hub digest marks as important.
    fix: "In `_lym/landing/summary.md`, under `## Merge danger`, change the line to `**Blast radius:** triage`, one word covering the dobby's triage step, the orch's triage texts and the triage strand's board writes."
---

### [MEDIUM] Stencil settles refusals D4 sends to the orch

**Location:** `contracts/stencils/beam/beam-template-triage-agent.md:57`
**Issue:** D4 lets the agent settle exactly two refusals itself: a listed note that no longer loads reports `gone`, and a note carrying `outsider_text` reports `waits`. Every other refused write it needs is an escalation. The stencil also reports a parked note, or one carrying `depends_on`, as `waits`. So a note that already carries `depends_on` is marked seen on a settle and never reaches the orch. The escalation bullet's phrase "the two refusals above" now covers four cases. The guard's way forward names `waits` for these refusals. That is the first part's text and does not license the stencil's wider rule.

### [LOW] A hand-on can post twice when the state write after it fails

**Location:** `internal/dobbyengine/triageagent.go#postTriageHandOn`
**Issue:** The line is posted before the state record clears `HandOn`. When that `UpdateState` fails, `concludeTriageAgent` sees `HandOn` still set on the next tick and posts the same `[dobby triage]` line again, with a second triage event.

### [LOW] A triage record that does not decode blocks every start

**Location:** `internal/dobbyengine/triageagent.go#startTriageAgent`
**Issue:** `StartTriageRecord` runs `state.UpdateJSON`, which refuses an existing file that does not decode before `start` runs. Only a conclusion removes the record, and none happens without an agent. So every `full` line then falls back to the orch, logged once per episode, until the file is removed by hand. No line is lost, but the triage agent stays off.

### [LOW] Digest help omits the triage agent among the deciding callers

**Location:** `internal/reportcli/digest.go:54`
**Issue:** `hubevents.decidingCallers` gains `agentname.RoleTriage` in this diff, but the user-facing description of `--important` still names only the operator, the orch, the arbiter, the tackler and the piecer. The triage agent settles no stop, so the closing "agents that settle stops alone" does not cover it.

### [LOW] Untested cleanup when the state write after a start fails

**Location:** `internal/dobbyengine/triageagent_test.go#TestTriageAgent`
**Issue:** `startTriageAgent` stops the strand and removes the triage record when the state write fails after a successful launch. If that broke, an agent the state record does not know of could keep writing under a standing record, and no subtest would fail.

### [LOW] Blast radius narrower than the diff

**Location:** `_lym/landing/summary.md:77`
**Issue:** `**Blast radius:** dobby` leaves out what the diff changes beyond the dobby. The orch's `role-autonomy.md` Releasing-notes sweep now skips a note with a `triage_skip` reason, `role-triage.md` changes how a `full` line reaches the orch, and `hubevents` marks the triage strand's writes important in `digest.md`.

## Focus verdicts

- At most one agent per dobby, `LineOwed` kept while one is in flight, and the fallback post on a failed start or a missing seam: correct, held by `TestTriageAgent`.
- The conclusion step for settled, escalate, an unreadable report and the deadline: each ends as D6 says. The record and strand are removed, and the in-flight state survives a restart. The double post is F2.
- Seen, held and due-listed sets: changed only by `markTriageListed` on a settle or a posted hand-on, skipped notes included. A failed hand-on leaves the notes unseen.
- `lym-settle` delivery: `settleTriageAgent` asks `deliversBatchedAt` with `agent.Level`, the line's level from `postTriage`'s loop, never `Report.Level(slug)` or `Triage.Level`. The event names the worktree as its beam, so the flush keeps it in scope.
- Code-level autonomy: `triageAgentTakes` and the prompt's write list ask `stopclass` through `lymActs`, and no new code compares a level. The rows read none, none, lym.
- `internal/boardengine/triageguard.go`: this diff only adds the record's writer and remover. The refusals of a removed note carrying `outsider_text` and of a set `depends_on` stand at the review base (`judgeTriageRemove`, `judgeTriageCreate`), delivered by the first part that the Takes line names, as is their test. No release can pass, since the guard requires a draft.
- Stencil against D4: draft only, no `depends_on`, no release, the never-list, the escalation cases and the report keys are all present. The wider refusal list is F1. No rule of `role-triage.md` is dropped.
- Orch texts, overview and glossary: they carry D7's and D8's wording, and the glossary line matches D8 word for word. The repository docs name no tooling beyond the repository's own subject.
- Keys and seams: declared, defaulted, kept out of run settings and the config-change notice, wired like the piecer's, and the launch sets no context cap.
- Tests: one broad table test; no tautological expectation or redundant test found. The coverage gap is F5.
- Change description: the door call `two-way` holds, since a revert restores the orch's triage and the new state key is tolerant. The blast radius is F6.

## Rejected

- The settle stays correct if the delivery level regresses to `Triage.Level`, because the harness sets the worktree and note level both to `full`. The code-tests fork itself judged this no finding: a wrong delivery path loses no data.
- The `two-way` door: the diff changes no record format another binary reads in a way that breaks it, since `triage_agent` is a tolerant optional key. A revert restores the orch's triage, and the agent's draft tasks are ordinary board entries.
- The settle event's actor is the full strand name, where the piecer uses its role label: `hubevents` marks both important by caller role, and D6 asks only that the actor be the triage agent.
