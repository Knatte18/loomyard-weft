```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines they touch, and whether each part is left correct.

**Per change, the set found:**

1. **`shedengine.HistoryEntry.StuckCause` (`stuck_cause`) and the fold rule in `foldsInto`.**
   - Set: `CountAtRow` (reads `Repeats`), `haltCause`, the `shedengine/doc.go` "The Stuck cause" section, `TestStep_StuckCauseOnItsEntry`, and the schema in `contracts/specs/loom-status-spec.md`.
   - Covered, except the status spec's history schema. It lists the per-entry annotations `routed_to`, `reroute_capped` and `block`, and the diff does not add `stuck_cause`. That is finding F1.
2. **`OutputPointer.StuckCause` set at the gate-exhaustion and timeout sites.**
   - Set: every `gateFailedReason` caller (`burlerfix.go:403`, `multillm.go:194` and `multillm.go:295`) and the two seat timeout arms.
   - Covered: all three `gateFailedReason` callers are marked, and both timeout arms are marked.
   - The accept-error and outputs-missing writer Stucks correctly carry no cause.
3. **New transient classes `board-claim`, `strand-lost` and `fixer-fork` in `shedengine/transient.go`, classified in `shedtransient.Class`.**
   - Set: `shedtransient/doc.go`, `seam_enforcement_test.go` (allowlist updated), `TestClassAndMark`, the loop's one transient re-step at `shedverbs/loop.go:463`, and `arbiterstop.Eligibility` (any transient is eligible).
   - Also in the set: the other `Class` readers (`landingshed/ctx.go:45`, `prreview.go:827`, `prsession.go:241`, `beamcli/pr.go:492`, `loomshed/samplersession.go:449`) and the prose-driver stencil `contracts/stencils/shed/shed-template-driver.md:85`.
   - The transient-mark rule at `pattern/PATTERN-shed-driver.md:157` still holds, since the mark is still translated at the producer boundary and never set on a verdict.
   - The docs are covered. How those readers behave with the new classes belongs to the correctness lens; no stale text was found.
4. **`errStrandGone` exported as `ErrStrandGone`.**
   - Set: `wait.go:620` and the comments in `run.go`. Covered: no `errStrandGone` reference is left.
5. **`websterengine.ErrFixerFork` and `fixerForkError`.**
   - Set: the `planfixer.go:172` and `verifyfixer.go:249` spawn sites and `shedtransient`. Covered.
   - The error text is kept verbatim, so callers that quote the message are unaffected.
6. **`boardengine.ErrClaimPushRefused` wrapping in `SetOwners`.**
   - Set: `claimBoardEntry` (`battencli/owner.go:225`, which wraps it with `%w`), the `CreateWorktree` closure (`wire.go:1145`), `shedtransient` and the `SetOwners` doc. Covered.
7. **`Deps.BoardSync` seam.**
   - Set: the `sheddriver/doc.go` optional-seam list, the `PATTERN-shed-driver.md` told-geometry list, battencli's `driverDepsFor`, and the `stopidentity_test` harness. All covered.
   - loomcli's `drivewiring.go` leaves it unwired. That is allowed, since the doc says an unwired seam only removes the row.
8. **Budget row now re-steps within the bound.**
   - Set: the `sheddriver/doc.go` row list and the "only hand back" sentence (both updated), the `budgetExhausted` doc (updated), the `drive_test` rows (re-seeded), `arbiterstop.go:75-77` and `:132`, `contracts/orchrole/orch-role.md:193`, `loom-status-spec.md:54-55`, and `shed-template-driver.md:173`.
   - Covered. Each of those texts stays true: the driver's row runs before the arbiter, the hand-back past the bound still goes to the parent, and the parent's resume still grants one more budget.
9. **`classOf` gives the bounded classes.**
   - Set: `recordHalt`, `ensureTracked`, `openFoundStop` and `TestGoDriver_HandBackClassOfAStop`. Its budget row was removed; the replacement coverage is in `lymsettle_test.go`'s budget row. Whether that removal counts as a loosened check is the tests lens's call.
10. **Pattern background `pattern/PATTERN-shed-driver.md`.**
    - Set: the `PATTERN.md` one-line entry for `PATTERN-shed-driver`. Its rule text is unchanged and still accurate.
    - No declared PATTERN changes are listed in the directive, so no declared-landing finding arises.
11. **Commit messages.**
    - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers are in the range.
    - The answer key asks for no bug fix, so the missing `Root-Cause:` trailer is no finding. Nothing else to judge under this heading.

**Findings:**

- **F1 — LOW, consistency.** `contracts/specs/loom-status-spec.md:69-73`: the status schema's history-entry annotations do not list the new `stuck_cause` key, while they list `routed_to`, `reroute_capped` and `block`.
  - Evidence: `internal/shedengine/status.go` (diff hunk adding `StuckCause` with `json:"stuck_cause,omitempty"`) and `loom-status-spec.md:69-73`.
  - Fix: add a comment line saying a Stuck entry whose producer named a cause carries `"stuck_cause": "gate-attempts" | "session-timeout"`, omitted otherwise.

No other member of the affected set is left wrong.

Tool calls:
1. Grepped `loom-status-spec.md` for the documented entry keys, the docs that list transient classes, any leftover `errStrandGone`, and parent-only budget claims, to find docs on the changed keys and claims that the manifest lacked.
2. Read `loom-status-spec.md` 45–80, the halt-reason and history-entry schema, because the manifest held only one grep line of it.
3. Grepped `pattern/` and `PATTERN.md` for `shedtransient`, test references to the new kinds, and transient readers in dobbyengine and arbiterstop, to check the rule documents and readers of the new classes.
4. Read `PATTERN-shed-driver.md` 150–185, the transient-stop rule, which the manifest did not hold.
5. Grepped the orch role, the dobby doc and the overview for claims about these stop kinds, to search for stale statements outside the manifest.
