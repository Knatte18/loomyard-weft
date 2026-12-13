---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    location: _lym/landing/summary.md:42
    summary: The Merge danger section calls the door two-way, although the diff adds a forks key to the session usage record that other lym binaries read and rewrite
    fix: "In _lym/landing/summary.md under ## Merge danger, change the line to `**Door:** one-way`. The session usage record (session-<id>.json under the run's _lym/usage, pushed with the run's records) gains a `forks` key (internal/shedrun/usage.go#SessionUsageRecord). Once records carrying it exist, a revert leaves them in place. An older binary that rewrites such a record keeps the undeclared `forks` key (WriteSessionUsage keeps any key the struct does not declare) beside totals it computed afresh, so a later binary subtracts stale fork figures from those totals. Leave `**Blast radius:** usage` as it is."
    origin: handler
  - id: F2
    severity: LOW
    class: design
    location: internal/shedadapters/sessionusage.go#fillFromTranscripts
    summary: A session whose own transcript carries no usage keeps the spec's model as its record model, so the cost split misses the forks' model and counts their cost twice
    fix: "In fillFromTranscripts, gather a second message count that adds each fork's `forkMessages` to `mainMessages` (both are map[string]int from tallyTranscript). Replace the `if model, ok := dominantModel(mainMessages); ok` block so that, when dominantModel(mainMessages) reports false, record.Model is set from dominantModel over that combined count. Extend RecordSessionUsage's doc line on the record's model to say the forks' messages decide it when the main transcript has none. With this, a record with no models list always names the one model its forks ran on, and sessionParts in internal/reportengine/costsplit.go finds the forks' take under that model."
    origin: lens:code-correctness
  - id: F3
    severity: LOW
    class: design
    location: internal/shedrun/usage.go#SubagentRole
    summary: A session with no role, which SessionEnd documents as reachable, gives its forks the bare roles -fork and -subagent, which the cost report prints as if they were role names
    fix: "In SubagentRole, when sessionRole is empty, return the suffix without its leading hyphen (\"fork\" or \"subagent\"), for example through strings.TrimPrefix on forkRoleSuffix and subagentRoleSuffix. Add one sentence to its doc comment stating that a session with no role gives \"fork\" or \"subagent\"."
    origin: lens:code-affected-set
  - id: F4
    severity: NIT
    class: consistency
    location: internal/reportcli/cost.go:40
    summary: The rewritten help paragraph has one line far wider than the lines around it
    fix: "In the `lym report cost` help text in internal/reportcli/cost.go, re-wrap the paragraph from \"it appears in, unpriced sessions included.\" to \"no dollars and counts its session as unpriced.\" to the width of the lines around it. The line ending \"over the same window. A part of unknown cost adds\" is the one to fix. Change no words."
    origin: lens:code-affected-set
---

### [MEDIUM] The change description calls a record-format change a two-way door

**Location:** `_lym/landing/summary.md:42`

**Issue:** The rubric makes a `two-way` call a finding when the diff changes a record format that another binary reads.
The diff adds the `forks` key to `SessionUsageRecord`, which `ParseRunUsage` reads on every machine's binary.
A revert does not remove records that already carry the key.
An older binary rewrites the file and keeps undeclared keys (`internal/shedrun/usage.go` `WriteSessionUsage`).
That leaves a stale `forks` list next to totals computed afresh, and a later binary's split then subtracts the stale figures from those totals.

### [LOW] Record model falls back to the spec's model when only forks carry usage

**Location:** `internal/shedadapters/sessionusage.go#fillFromTranscripts`

**Issue:** `record.Model` starts as `end.Model`, which is empty for the engine's default model or names it by an alias.
Only `dominantModel(mainMessages)` replaces it.
When the session's own transcript has no usage message and every message ran on one model, the record has no models list, and its model is the spec's.
`sessionParts` then looks up the forks' take under the spec's model and finds none.
It keeps the session's full cost, forks included, under the session's role, and adds each fork's cost again under the fork's model.
The reach is narrow, since the main transcript normally carries the spawning message.

### [LOW] Forks of a role-less session get bare-suffix roles

**Location:** `internal/shedrun/usage.go#SubagentRole`

**Issue:** `SessionEnd.Role` is "empty when the spec named none" (`internal/shuttleengine/sessionend.go:13`).
`SubagentRole("", …)` returns `-fork` or `-subagent`, and `nameOrNoData` (`internal/reportengine/costmarkdown.go:67`) prints these as they are.
The session's own row reads as no data, but its fork rows read as roles named `-fork`.

### [NIT] Uneven wrap in the cost help text

**Location:** `internal/reportcli/cost.go:40`

**Issue:** This is CLI help output, not a comment.
One line of the rewritten paragraph is much wider than the lines around it.

## Rejected

- Lens code-correctness's rounding concern on `left := *model.CostUSD - take.costUSD`: both sides sum the same per-message prices in a different order, and the token-equality test drops the case where the remainder would be zero, so no residue part arises.
- An unpriced session model beside priced forks on that model (session `b` in run r3) adds the forks' dollars where the old split added none. The writer cannot produce this case, since `PriceMessage` fails only for a model the price table lacks. The help text already says a known cost adds even when another cost of the same run is unknown.
