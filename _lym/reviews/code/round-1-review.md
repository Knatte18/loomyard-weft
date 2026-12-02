---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/gatecli/copies.go#mergeCopies
    summary: The merged record of a --copies tier run keeps only the first copy's guard_kills, so a kill in any other copy never reaches the one record written for the tier run.
    fix: "In internal/gatecli/copies.go mergeCopies, after `merged.record.Failures = slices.Clone(merged.record.Failures)` add `merged.record.GuardKills = slices.Clone(merged.record.GuardKills)`, and in the fold loop beside `record.Failures = append(record.Failures, other.Failures...)` add `record.GuardKills = append(record.GuardKills, other.GuardKills...)`. Extend mergeCopies' doc comment to say the merged record lists every copy's guard kills, copy by copy."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmwire/messages.go:6
    summary: farmwire.GuardKill, a run message, changes shape without the ProtocolVersion bump the package doc requires; the Hello precedent the change description cites is the one message the doc exempts.
    fix: "Bump `const ProtocolVersion = 4` to 5 in internal/farmwire/messages.go, as internal/farmwire/doc.go:61 (\"A change to their shape bumps ProtocolVersion.\") requires; every other site reads the constant (gateslot/farmlease.go:184, farmserve/dial.go:185, farmlisten/relay.go:107, tests), so no other code changes. In _lym/landing/summary.md, replace the Design decisions bullet that says the new fields leave ProtocolVersion as it is, citing Hello's threads, with one saying the protocol version is bumped for the GuardKill shape change, and drop the claims about an older farm's kill entry there and in the gateslot.GuardKill doc comment only if the bump makes such a farm unreachable (unverified: whether a caller still runs on a farm of the previous protocol before its update)."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The Merge danger door is called two-way, yet the diff changes the gate run record format other lym binaries read from the hub's shared run-log directory and the farm run message the farm server binary reads.
    fix: "In _lym/landing/summary.md's `## Merge danger` section, change `**Door:** two-way` to `**Door:** one-way`. Keep `**Blast radius:** gate`."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmattempt.go#runFarmAttempt
    summary: A farm attempt that finished with low free space is recorded through noVerdictResult, which drops result.GuardKills, so a guard kill in that run is missing from its record despite the new doc.go claim that every tier run's record lists the guard's kills.
    fix: "In internal/gatecli/farmattempt.go runFarmAttempt, inside `if noVerdict != \"\" {` after `farm = noVerdictResult(...)`, when `finished` is true append each `result.GuardKills` entry to `farm.record.GuardKills` as `gateslot.GuardKill{Binary: kill.Binary, PID: kill.PID, Dir: kill.Dir, Filter: kill.Filter, HeldMB: kill.HeldMB, SlicePressure: kill.SlicePressure}`, the same conversion the verdict branch uses."
---

### [MEDIUM] A --copies tier run's record drops every copy's kills but the first's

**Location:** `internal/gatecli/copies.go:106-153`

**Issue:** `runTierCopies` runs each copy through `runTierCommands`, so each copy's `finishTierRun` fills its own `record.GuardKills`.
`mergeCopies` starts the merged record from copy 1's record and folds copies 2..N field by field (counts, `Launches`, `Failures`, `TimedOut`, exit code), but never folds `GuardKills`.
`run.go:937` writes only the merged record, so a guard kill in copy 2 or later never lands in any record.
That defeats the board entry's goal of reading real kills from each gate run record, and contradicts `internal/gatecli/doc.go:81`.
The merged record also shares copy 1's slice, which the fix clones as it does `Launches` and `Failures`.

### [MEDIUM] The GuardKill shape change skips the protocol bump the farmwire doc requires

**Location:** `internal/farmwire/messages.go:6`, `internal/farmwire/runmessages.go:100-109`

**Issue:** `internal/farmwire/doc.go:60-61` says of the run messages: "A change to their shape bumps ProtocolVersion."
The diff adds five fields to `farmwire.GuardKill` and leaves `ProtocolVersion = 4`.
The change description justifies this with Hello's `threads`, but `doc.go:103-105` exempts only fields a later build appends to Hello, and `GuardKill` is not Hello.
The repository's own written rule outranks the convention the summary infers.

### [MEDIUM] The Merge danger door is called two-way across a format change other binaries read

**Location:** `_lym/landing/summary.md` (`## Merge danger`)

**Issue:** The rubric makes a `two-way` call a finding when the diff changes a record format another binary reads.
`gateslot.RunRecord` gains `guard_kills`. That record is written to the hub's shared run-log directory (`internal/gatecli/report.go:96-101`), which every worktree's `lym` reads through `gateslot.ReadRunRecords`.
`farmwire.GuardKill` gains fields the farm server binary, of its own build, sends.
Both changes are additive and tolerant, so `gate` stays the right blast radius, but the door is one-way.

### [LOW] A farm attempt with no verdict drops the kills its finished result carried

**Location:** `internal/gatecli/farmattempt.go:339-371`

**Issue:** When `finished && result.LowFreeSpace`, the attempt goes to `noVerdictResult`, which builds a record without `result.GuardKills`.
The farm sets `LowFreeSpace` on a result whose `GuardKills` the runner has already filled (`internal/farmserve/runsession.go:177`, per the correctness lens).
The no-verdict record is kept beside the local rerun's (`farmroute.go:124`), so a farm kill in such a run is recorded nowhere.
This is rare, because it needs a kill and low free space in the same run, but it falsifies the new package doc's "Every tier run's record" claim.
A `Refusal` result has no kills, so only the low-space branch matters.

## Rejected

- code-tests LOW, `farmattempt.go:361` caller-side conversion untested: no rule requires this test. The rubric's test economy makes a missing test a finding only for a behaviour that broke before or guards something critical, and a study field is neither.
- code-tests LOW, `runner_integration_linux_test.go:419` checks only `Binary`: this is the same uncritical case. The integration case exists to prove the wire carries the kill, and pinning every field there would add a narrow assertion to an expensive test.
- code-tests NIT, record JSON key `guard_kills` unpinned: the lens itself notes the rubric requires no test here, and the record is no input whose break loses data or run state.
- code-scope LOW, no-verdict path: the same defect as F4, kept once under the correctness lens.
- code-affected-set F2, no-verdict path: the same defect as F4.

Holistic checks that raised nothing:
- `killTree`'s `HeldMB` is `kill.tree.held >> 20`, the same figure as the logged `held_mb`, and `Dir` and `Filter` are the values the printed line uses.
- A rerun builds fresh stops, so its record does not repeat the first run's kills.
- `SlicePressureOnly` reads the moved field.
- `omitempty` on `guard_kills` keeps old records and readers unchanged, and no reader uses `DisallowUnknownFields`, which agrees with PATTERN-tolerant-records.
- The tests' expected values are literals, and the `pressureKills` count gave way to a full, stricter kill comparison, so nothing was loosened.
- The record and doc comments name no tooling, and no PATTERN changes are declared for this round.
