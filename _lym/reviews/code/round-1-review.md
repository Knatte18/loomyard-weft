---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/doc.go:520
    summary: The rewritten sentence promises a rule line for each local tier run of a --host farm call, but in a plain worktree farmBar names no reason and a run the machine weighing places locally prints none.
    fix: "In internal/gatecli/doc.go, replace line 520 with: \"A call whose `--host` names the farm prints one line for each tier run a rule keeps on this machine, naming the rule.\" Keep line 521 as it is. This matches run.go:613-616, where the line prints only when farmBar returns a reason and asksForFarm is true."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/cli.go:224
    summary: The testRequest.host field comment says an empty --host reads beam.gate_host, the same over-claim the diff corrected in the placeOn and asksForFarm comments.
    fix: "In internal/gatecli/cli.go, replace the comment above the host field with: \"// host is the --host value, auto, local or farm; empty reads beam.gate_host in the hub's own worktree with the farm on, and places as auto elsewhere.\" This matches run.go:198-199, where gateHost runs only under that guard and placeOn otherwise stays empty."
---

### [MEDIUM] The stays-local sentence over-claims for a plain worktree

**Location:** `internal/gatecli/doc.go:520`

**Issue:** The new sentence says a call whose `--host` names the farm prints one line naming the rule that keeps each tier run on this machine.
In a plain worktree, run.go:198 skips placeOn's resolution, so placeOn stays empty, and farmBar (farmroute.go:129-159) has no case for a plain worktree.
A tier run there with no other bar goes to `placeTier`, which weighs as auto; when it places the run locally with an empty cause (run.go:622-626), no line prints.
That leaves a local tier run of a `--host farm` call with no line, which the sentence promises.
The task exists to make this text claim no more than the code does, so the gap sits in its own goal.
Narrowing the sentence to the runs a rule keeps local matches the print site exactly.
The plain-worktree placement itself is pre-existing and filed separately per the change description, so the fix only touches the text.

### [LOW] The --host field comment still says an empty value reads beam.gate_host

**Location:** `internal/gatecli/cli.go:224`

**Issue:** The comment says "empty reads beam.gate_host".
The setting is read only in the hub's own worktree with both farm keys set (run.go:198-199).
The diff narrowed the same claim in the placeOn field comment and the asksForFarm comment, so this sibling now disagrees with them.

## Rejected

- Research preambles at `docs/research/farm-dotnet-live-trial.md:9` and `docs/research/README.md:241`: they record a study's outcome at a point in time, and "asks the farm for" still holds under the narrowed reading.
- The silent row's empty `wantLine`: `strings.Contains` with an empty string passes trivially, but the row's `silent` check carries it and fails if the line prints for a call that did not ask for the farm.
- The change description's claims, Merge danger (two-way, gatecli) and tooling names: each checked against the diff and code with no discrepancy found; the diff changes comments and test rows only.
