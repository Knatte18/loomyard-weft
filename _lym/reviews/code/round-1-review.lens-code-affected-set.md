```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I looked at what reads, calls, asserts or describes it, and checked whether the diff left any of it wrong.

**Per change, the affected set:**

1. **`TenterPolicyState` gains `Lag` (dobby state key `tenter_policy.lag`).**
   - `state.go:94` holds the field with `omitzero`, and reads and writes go through `ReadState`/`UpdateState` as before. Covered.
   - `tenterpolicy_test.go`'s `seen` helper and its rows are updated. Covered.
   - No doc describes the state file's keys. Nothing to update.
2. **`TenterPolicyDeps.LagLine` seam.**
   - The only producer is `hubTenterPolicy` in `dobbyprime.go`, and `dobbydeps.go` wires it unchanged. Covered.
   - The `Deps.TenterPolicy` comment in `loop.go:292`, the watch section of `doc.go`, and the file header and doc of `tenterpolicy.go` are all updated. Covered.
3. **New `tenting.AgentPolicyLag`, a second reader of the grants file's format.**
   - The `pattern/PATTERN-sole-parsers.md` list now names it. Covered.
   - The one-liner in `PATTERN.md` stays generic. No change is due there, and the directive declares no PATTERN changes.
   - The `tenting.go` package doc now lists it. Covered.
4. **Rename `agentPolicyFile` → `AgentPolicyFile`.**
   - The only references are `tenting.go:676,686` and `dobbyprime.go:90`. No stale reference is left.
   - `shuttleengine/tenterreach_test.go:67-68` asserts the literal path, not the symbol, so it is unaffected. Covered.
5. **`runTenter` wraps stderr in `WithoutSkippedReadOnlyLines`.**
   - Its only caller is `main.go:90`.
   - `main_test.go:243` (usage line) still passes through the filter unchanged.
   - In tenter v0.13.1, `printLine` (`cli/command.go:491`) and `namespace_linux.go:64` write to `at.stderr`. The child's stdio is `os.Stderr` (`supervise_linux.go:816`, `freeze_linux.go:351`), so it is untouched.
   - No doc other than historical research text quotes the line. Covered.
6. **The lag line's text** (names the orch's action and the operator's approval).
   - It is read by the `tenting.go` package doc (lines 26–27) and the header comment of `agentpolicy/grants.yaml` (lines 269–270). Both still say the operator copies the policy into `_tenter/`, while the record and the new line say the orch writes it and the operator only approves it. **Not covered** (finding 1).
7. **Lines removed from the budget-alert section of `doc.go`.**
   - The function docs in `tenterbudget.go` still state one line per event, the host limit and the 253-byte host cut (through `maxHostLength`).
   - The event's time in the line (`at %s`) is now stated nowhere. **Partly covered** (finding 2).
8. **Docs.**
   - `docs/overview.md`, `docs/research/README.md` and the preamble of `trial-step3-rer-c9a015-decisions` are updated, which meets `PATTERN-research-preamble`. Covered.
   - `docs/tenter-network.md:6,110` stays neutral about who writes the file. Covered.
9. **Commit messages** (3 commits).
   - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers.
   - No test assertion is loosened: every old row of `TestWatchTenterPolicy` survives as a row with the same or a stricter expectation.
   - The body of `c34dc4822` matches the code. Covered.

**Findings:**

1. **LOW · consistency** · `internal/tenting/tenting.go:27`, and `internal/tenting/agentpolicy/grants.yaml:269`.
   - Summary: both texts still say "An operator copies that grants file into a hub's `_tenter/`" ("The operator copies it into _tenter/" in the YAML). The new lag line (`dobbyprime.go:86`) and the record's decision say the orch brings the hub's copy in line and the operator only approves it.
   - The diff edits the same package-doc block (adds `tenting.go:22-23`) and leaves this line contradicting the new contract.
   - Evidence: `tenting.go:26-27`, `agentpolicy/grants.yaml:269-270`, `dobbyprime.go:86`, and the record's "Change" bullet 1.
2. **NIT · consistency** · `internal/dobbyengine/doc.go:731-734` (budget-alert section).
   - Summary: the removed bullet stated that an alert line names the event's time. The doc of `tenterBudgetLine` (`tenterbudget.go:226-228`) lists budget, limit, amount, host and enforcement but not the time, which the line renders as `at %s`. That part of the line's contract is now stated nowhere.
   - Evidence: the diff hunk of `doc.go` at lines 108–110, and `tenterbudget.go:226-239`.

Tool calls:
1. Grepped for `agentPolicyFile`/`AgentPolicyFile`/embeds and for docs naming the tenter policy or the skip line, plus file lengths. My context lacked the rename's references and the full doc set.
2. Read `docs/tenter-network.md` (who writes the policy), the decision section of the research report, the `tenting.go` package doc, and `board-policy-notes-spec`. My context lacked their wording.

I created no throwaway repositories.
