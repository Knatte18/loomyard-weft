---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/tenterpolicy.go:52
    summary: a failed lag read (unreadable, unparsable or non-mapping grants.yaml) returns before the change-line branch, so a policy change made while the file does not parse no longer posts the approval line it posted before the diff
    fix: "In watchTenterPolicy, stop returning on a LagLine error. Read the state first, then call LagLine into (lag, lagErr); when lagErr is non-nil set lag = seen.Lag so the lag memory is kept. Run the change-line post and the state write as now, and return errors.Join(postErr, lagErr) at the end, so the step still fails and logs while the file does not parse. Update the doc comment's line \"A failed read posts nothing\" to say a failed lag read keeps the lag last posted and still posts the change line. In internal/dobbyengine/tenterpolicy_test.go, rename the row AFailedLagReadPostsNothing to AFailedLagReadStillPostsTheChange and expect wantPosts []string{tenterPolicyChangeLine}, wantSeen TenterPolicyState{Fingerprint: \"b\"}, wantErr true. Unverified: that the changed row fails against the current code, which it should since the current code posts nothing."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/dobbyengine/doc.go:726
    summary: the lag memory is the whole rendered line (grants path, shipped file, approve line), so a binary that rewords the line posts an unchanged key set again, while doc.go, the tenterpolicy.go header and the change description promise once for each set of keys
    fix: "Reword the promise to what the code does. In internal/dobbyengine/doc.go:726 replace \"once for each set of keys\" with \"once for each lag line, so a binary that rewords the line names the keys again\" (keep the file at or under 1000 lines). In internal/dobbyengine/tenterpolicy.go:3 replace \"once for each lag\" with \"once for each lag line\". In _lym/landing/summary.md replace \"once for each distinct set of keys\" with \"once for each distinct lag line\" and in its design decisions \"once per set of keys\" with \"once per lag line\"."
  - id: F3
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/tenterbudget.go:227
    summary: doc.go's removed budget bullet was the only text stating that an alert line names the event's time; tenterBudgetLine's doc lists the other parts but not the time it renders
    fix: "In internal/dobbyengine/tenterbudget.go:227 change the doc line to \"It names the budget, its limit, the amount, the host when the event has one, whether tenter enforced it, and the event's time.\""
---

The diff makes both changes the board entry asks for, with no tenter change.
The prime dobby's tenter policy watch, an existing orch notice path, names the grants file and the differing keys and edits no approved file.
`lym tenter` drops tenter's skipped read-only line for every `missing: skip` entry.
I checked the filter against tenter v0.13.1's source.
`printLine` writes one `Fprintf` per line to the cobra error writer, opening with `lym tenter: `.
The confined program's stdio is `os.Stderr` (`cli/supervise_linux.go:816`, `cli/freeze_linux.go:351`), so the summary's claim that the child's stderr is untouched holds.
Every tented start runs the lym binary with `tenter run` (`Confinement.Argv`), so it reaches `runTenter` and the filter, and the research report's claim holds.
In the shipped policy, `worktree-claude` is the only `missing: skip` entry.

### [MEDIUM] A failed lag read withholds the policy change line

**Location:** internal/dobbyengine/tenterpolicy.go:52

**Issue:** `LagLine` runs before the state read and the change-line branch.
Its error returns at once.
An orch edit that leaves `grants.yaml` unparsable, or any read or parse failure of the file, therefore stops the approval line that the watch posted before the diff for that same change.
Only the dobby log's step-failure episode records it.
The test row `AFailedLagReadPostsNothing` pins this behaviour.
The lag check is an addition, and its failure should not remove the existing notice.

### [LOW] The lag memory keys on the whole line, not the key set

**Location:** internal/dobbyengine/doc.go:726

**Issue:** `TenterPolicyState.Lag` stores the rendered line, and `watchTenterPolicy` compares it whole.
A deploy that rewords the line in `hubTenterPolicy`, or changes the approve line or the grants path, posts the same keys again.
The docs and the change description say "once for each set of keys".
Re-posting after a reword is harmless, so the fix brings the text in line with the code.

### [NIT] The budget line's time is stated nowhere after the doc.go trim

**Location:** internal/dobbyengine/tenterbudget.go:227

**Issue:** To hold `doc.go` at the 1000-line cap, the diff removed the budget bullets.
The other removed facts still stand elsewhere:
- one line per `session_bytes` and `daily_bytes` event, in `alertTenterBudgets`' doc;
- the 253-byte host cut, through `maxHostLength`.
The event's time in the line is now stated in no doc.

## Rejected

- code-correctness NIT (a failed `UpdateState` after a successful post posts again): this already held for the change line before the diff, and the diff only extends the existing retry rule to the lag line.
- code-affected-set LOW (`tenting.go:27` and the `agentpolicy/grants.yaml` header say the operator copies the policy into `_tenter/`): the diff does not change those lines or what they describe. `OutdatedAgentPolicyWayForward` still gives the copy as a host-shell step, and the record's premise that the orch writes the policy held before this change. So the diff makes nothing stale there.
- code-scope LOW (tests are new functions, not rows of existing tests): both behaviours are new and no existing `internal/tenting` test covers either, so the test-economy rule admits a table test each. Both sit in the existing `tenting_test.go`, which meets the entry's ask to prove the changes in `internal/tenting`'s tests.
