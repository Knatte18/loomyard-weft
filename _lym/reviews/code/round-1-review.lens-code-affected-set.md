```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff forces outside the lines it touches.

**Per change, the set found:**
- **Arbiter and unsettled-halt chase lines** (`chaseLine`; `stopWayForward` and `battenStopWayForward` added): every assertion is in `severe_test.go` (the ArbiterStall and UnsettledHalt helpers and `TestSevereHalts_ARecordedArbiterStallKeepsItsMemoryThroughAFailedRead`), all updated. No other file quotes the old text. The package doc at `doc.go:256-257` is updated. Covered.
- **`readRunStall` and `readStopStall` now return slices; `chaseStall` and `chaseLine` now take `severeStop`:** the only callers are in `severe.go`, and no callers exist outside `internal/dobbyengine`. Covered.
- **State record shape: `place` and `covered_at` added to `StallState`, `sameStall` extended:** read only by dobbyengine. The `StallState` doc is updated. The `SevereState.Stalls` doc is not (finding 1). The summary's claim about older binaries does not hold (finding 3).
- **Precedence: several stop stalls side by side, with covers:**
  - `doc.go` has the new cover bullet and drops "comes before any other stall of the stop". Covered.
  - The `severe.go` file header is updated. Covered.
  - The Chases section of `contracts/orchrole/role-autonomy.md` is updated, but its cover wording is narrower than the code (finding 2).
  - `contracts/orchrole/orch-role.md:103` only points at the Chases section. Covered.
  - `docs/research/orch-unattended-rules.md:36-42` is a "Built since" history that this task's kinds were never in. Not left wrong by this diff.
- **PATTERN entries:**
  - daemon-wakeups: no new loop. Covered.
  - tolerant-records: the record is still written through `state.UpdateJSON`. Covered.
  - test-speed: the new test is tier0 with `t.Parallel`. Covered.
  - No PATTERN changes are declared, and none are needed.
- **Commit messages:** the review range has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none are needed. The removed arbiter-beside-orch-halt test row is folded into `AnArbiterChaseCoversTheOrchHaltAtItsStopAcrossARestart`, which asserts the same chase key with a stronger count. Covered.

**Findings**

1. **LOW, consistency** — `internal/dobbyengine/severe.go:159-160`
   - The `SevereState.Stalls` doc still says "at most one of its stop or driver". `readRunStall` now returns the arbiter, unsettled-halt and `settle: orch` halt stalls of one stop side by side, plus a driver stall.
   - Evidence: `severe.go:159`, `severe.go:453-503`, `stopstall.go:108-117`.
   - Fix: say the stop's own stalls, each open question, and the running child's stalls.

2. **LOW, consistency** — `contracts/orchrole/role-autonomy.md:43-45`
   - The role text says a chased stall covers only "a stall that opens there meanwhile".
   - `coverStall` covers every stall at the place that is not yet chased, including one that opened before the covering chase. For example, a question asked before a verify stall opens and is chased at once gets covered.
   - Evidence: `severe.go:377-393`, where the predicate has no `Since`-versus-`ChasedAt` test; and `role-autonomy.md:44`.
   - Fix: say "a stall there not yet chased gets no chase of its own".

3. **LOW, consistency** — `_lym/landing/summary.md`, Merge danger
   - The summary says an older binary "keeps and ignores" `place` and `covered_at`.
   - `saveSevere` rewrites `run.Severe` from the struct through `UpdateState`, which decodes into `State`. An older binary therefore drops both fields on its first rewrite. Stalls without a place then neither cover nor are covered, and covered stalls are chased.
   - The door stays two-way, but the claim is wrong.
   - Evidence: `state.go:168-174` and `severe.go:772-781`.
   - Fix: say an older binary drops the fields on its next write, and a stall it rewrote covers nothing.

**Tool calls**
1. grep for the old chase-line text, outside callers of the changed functions, and docs naming the chase: the manifest lacked the repository-wide search.
2. Read `orch-role.md`, the research doc and the `doc.go` stall section: these docs were not in the manifest.
3. grep for external `Stalls` and `StallState` readers: the manifest had nothing outside the package.
4. Read `UpdateState` in `state.go`: needed to check what an older binary does with the new fields.

No throwaway repository created.
