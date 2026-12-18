```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I walked each function and branch the diff adds or changes with concrete inputs.

**Per function or branch: the case I ran, and whether it is correct**

- **`GrantedHardCap`, no grant file.** `ReadHardCapGrant` returns found=false and err=nil, so it returns `hardCap`, nil. Correct.
- **`GrantedHardCap`, grant file unreadable or not YAML.** It returns `hardCap` and the error. Correct: the Bouncer's wrapper warns and keeps the cap unraised, and the verb refuses with `circlingWayRetry`.
- **`GrantedHardCap`, grant present, `hardCap` == 0.** It returns 0, nil, so "no cap" stays "no cap". Correct.
- **`GrantedHardCap`, fresh grant past the cap (round 4, cap 3, digest matches).** max(3,4)+1 = 5, so round 4 runs and round 5 is at the cap. Correct; this is the reported case.
- **`GrantedHardCap`, fresh grant at the cap (round 3, cap 3).** Returns 4, the same as before the change. Correct.
- **`GrantedHardCap`, fresh grant below the cap (round 1, cap 3, as in the `TestRecordHardCapGrant` "second grant" row).** Returns 4. Correct.
- **`GrantedHardCap`, escalation record at the granted round missing (new generation, round not reached yet).** `escalationDigest` wraps `fs.ErrNotExist` with `%w`, so `errors.Is` matches and it returns `hardCap`+1. Correct.
- **`GrantedHardCap`, escalation record present but unreadable (EACCES).** Returns `hardCap` and the error. Correct and reported, not swallowed.
- **`GrantedHardCap`, digest differs.** Returns `hardCap`+1. Correct for a later generation. One collision case is finding F1 below.
- **Lifecycle of the record the grant hashes.** `writeEscalation` runs only when no record exists: `escalateRecording` rewrites nothing for an existing record. `rejudge` archives the verdict, ledger and next focus, never the escalation. `retireContinue` runs at round R only when `atHardCap(R)` is true, and a fresh grant makes it false. The accept-only retire paths cannot follow a grant, because `continue --extra-round` records the continue and `ErrCirclingDecided` refuses a second decision. So the digest stays stable from the grant until round R+1 is judged. Correct.
- **`grantedHardCap` (Bouncer wrapper), error.** Warns and returns `hardCap`, since `GrantedHardCap` returns `hardCap` on every error branch. Correct.
- **`Bouncer.atHardCap`, amendment generation (AmendAllowance 1, HardCap 3, fresh grant at round 2).** The clamp gives a cap of 2, raised to 3. Round 2 continues and round 3 re-escalates. Correct.
- **`circlingVerb` cap check, `continue --extra-round` at latest 4, cap 3.** The grant is recorded first. `GrantedHardCap` then hashes the same record and returns 5; 4 &lt; 5, so the continue is recorded. Correct.
- **`circlingVerb`, re-run without `--extra-round` after the "grant stands" refusal.** Same result: 5. Correct.
- **`circlingVerb`, latest 5 after the granted round 4 ran (cap 3).** 5 &gt;= 5 and the escalation is pending, so it refuses and names `grantedCap` 5. Correct.
- **`circlingVerb`, `hardCap` 0.** `grantedCap` is 0 and the `hardCap &gt; 0` guard skips the check. Correct.
- **`RecordInScopeContinue`, non-decision cause with and without a grant.** The same truth table as `GrantedRounds` != 0, and errors propagate. Correct.
- **`TestBouncer_Escalation_RecordedDecision` new row (cap 1, fresh grant at round 2).** Cap 3, so the result is Stuck and budget-exempt. Under the old rule the cap was 2, so the round re-escalated. Correct, and it reaches the max branch.
- **`TestRecordHardCapGrant` cap assertion.** Without a grant the cap is 3; with a fresh grant at round 1 it is max(3,1)+1 = 4. Correct.

**Findings**

- **F1. LOW, design.** Location: `internal/shedadapters/capgrant.go:89-96`, `GrantedHardCap`.
  - A grant carried into a later generation counts as fresh whenever that generation's escalation record at the same round number is byte-identical to the one the grant hashed.
  - The record holds only the round, cause, state marks, slug, run-dir paths and the cause detail; it holds no generation number or timestamp (`internal/shedadapters/escalation.go:78-97`). The peer-service-pairing brief, `round-4-escalation.md`, shows this.
  - Two generations that escalate the same round with the same cause, state and detail (the same open finding ids, or the empty detail of a hard-cap escalation) therefore get the same digest.
  - In that case the cap jumps from `hardCap`+1 to max(`hardCap`, R)+1, and `GrantedHere` tells the arbiter the grant was made "this round". That buys a second extra round in a segment meant to hold one grant per run.
  - Before this change the digest decided only `GrantCarried` in the facts. Now it also sets the cap.
  - Fix: tell generations apart by something that differs between them, such as the generation number recorded in the grant and compared with the run directory's generation record. Do not rely on the hash of a record whose content can repeat.

**Outside this lens**

- `circlingVerb` reads the unclamped perch cap while `Bouncer.atHardCap` applies the amendment clamp, so the two caps can differ in an amendment generation. This was already so before the diff, and the diff does not widen it.
- The `circlingFake` stub, `hardCap + granted + grants`, still models the old add-one rule. No current row reaches the case where the two rules differ.

No throwaway repositories were created.

Tool calls:
1. `sed` of `peer-service-pairing/_lym/reviews/plan/round-4-escalation.md` lines 8–80. My context held only its frontmatter, and I needed the brief body to see whether a record's bytes can repeat across generations.
