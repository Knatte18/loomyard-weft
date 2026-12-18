```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change in the diff to a goal point of the decision record and listed any point the diff does not build.

**Decisions** (from the decision record's `## Goal`; the record has no `Added after Discussion` entries)
- **G1:** name waiting issues by their count and first few numbers only, never the whole list.
- **G2:** above a threshold of untrusted open issues, skip the agent start and post one line to the orch, so a flood costs one notice and no agent run.
- **G0, the Seen paragraph:** the problem the goal states, which is a slow listing, a prompt full of numbers, and GitHub API calls every interval.

**Changes and what they trace to**
- **C1:** `intakeagent.WaitingSummary` and `WaitingNamedFirst` in `internal/intakeagent/waiting.go`, plus `waitingClause` in `internal/dobbyengine/intake.go:259` → G1.
- **C2:** the `waiting_summary` field on every output of `intakeStart` (`internal/boardcli/intakestart.go`), the module's `intakeStart.WaitingSummary`, and `waitingLine(summary)` in `internal/autonomyengine/intake.go:292` → G1.
- **C3:** `FloodThreshold` and the flood branch of `intakeStart` (no agent starts, `"flood":true`, only the first five issues under `waiting`) → G2.
- **C4:** the module's flood memory (`intakeMemory.Flood`, `floodLine`, `mailIntakeLine`, the switch in `runIntake`) → G2, for the "one notice" part.
- **C5:** `ReadOpenIssues` skips fetching comments for an issue whose author is untrusted (`internal/hubissues/hubissues.go:198`) → G0. The Idea bullets do not ask for it, but it serves the Seen's API-call cost and is part of what makes "a flood costs one notice" hold for each listing. It traces, so there is no finding.
- **C6:** the docs, stencils and package docs (`role-intake.md`, `autonomy-kind-intake.md`, `docs/overview.md`, the `doc.go` files, the command help) → forced by C1–C4.
- **C7:** the tests (`intake_test.go` flood test, the fake `author` field, the flood ticks in `handover_test.go`) → forced by C1–C5.

**Decisions and the changes that build them**
- **G1:** C1 and C2 build it for the orch's lines. Nothing builds it for the agent's start prompt (finding F1).
- **G2:** C3 and C4 build it, but the threshold counts something other than untrusted open issues (finding F2).
- **G0:** C5 builds it, with C1–C4.

**Findings**

**F1 — MEDIUM, class `scope`**
- **Location:** `internal/intakeagent/agent.go:153-155` (not in the diff; the gap sits beside `internal/boardcli/intakestart.go:111` in the start request's `Issues: issues`).
- **Summary:** G1 is not built for the agent's start. The Seen names that start as the place where every waiting issue's number appears. `Prompt` still writes one `- #N` line per listed issue, untrusted ones included, so the prompt names the whole list of waiting issues. The cap is only up to `FloodThreshold`, which is 20.
- **Evidence:**
  - `agent.go:153-155` writes the per-issue lines.
  - `intakestart.go:68` appends every untrusted issue to `issues`.
  - The change description admits the gap under Design decisions: "The agent's prompt still lists the waiting issues it reports on, now bounded by the same threshold."
- **Fix:** have the start prompt name waiting issues through `WaitingSummary`, or have the parent rule the bounded list acceptable.

**F2 — MEDIUM, class `scope`**
- **Location:** `internal/boardcli/intakestart.go:76`, with `internal/autonomyengine/intake.go:206`.
- **Summary:** G2 asks for a threshold on untrusted open issues. The diff instead counts the waiting issues left after the payload's leave-outs. The timer leaves out every issue it has already named, so the count is only the issues not yet named.
  - A flood that arrives at 20 or fewer per interval never trips the cap.
  - Untrusted open issues can grow without limit, and each interval still sends a waiting line to the orch, so the flood costs many notices, not one.
  - Agents still start over trusted issues.
  - The change description presents this as a design decision ("only a burst of more than the threshold within one interval is a flood"). The record holds no such entry.
- **Evidence:**
  - `intakestart.go:64` leaves out named issues before the count at `:76`.
  - `intake.go:206` passes `NamedWaiting: memory.Waiting` in the payload.
  - The decision record's Idea: "Above a threshold of untrusted open issues, skip the agent start".
- **Fix:** count every untrusted open issue no entry records, named ones included, toward `FloodThreshold`, or have the parent rule the per-interval reading.

No throwaway repository was created.

Tool calls:
1. Read `internal/intakeagent/agent.go:136-168` (`Prompt`). My context had only grep lines of that file, and checking G1 for the agent's start needed to show the prompt still writes each issue's number.
