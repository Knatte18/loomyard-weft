```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens. For each change the diff makes, I looked for everything that calls, reads or asserts it, and checked whether the diff leaves any of it wrong.

**Per change: the set found, and whether it is covered**

1. **`shedadapters.GrantedRounds` → `GrantedHardCap(runDir, hardCap)`, and the private `grantedRounds` → `grantedHardCap`.**
   - Covered: the callers `loomcli/circling.go:539-540`, `shedadapters/bouncer.go:1371` and `shedadapters/circling.go:123`. Grep finds no remaining reference to `GrantedRounds` or `grantedRounds` in Go.
   - Covered: the test `shedadapters/circling_test.go:232-237`.
   - Covered: the doc sites `shedadapters/doc.go:208-210`, the `capgrant.go` header, `arbiterstop/budget.go:20-21` and the `atHardCap` doc at `bouncer.go:1358`.
2. **`circlingDeps.grantedRounds` → `grantedHardCap(subdir, hardCap)`.**
   - Covered: the production wiring at `circling.go:539` and the fake at `circling_test.go:111`.
   - Left stale: the fake's field comment at `circling_test.go:77-78` still describes the old rule. The fake also still models the old rule, so no loomcli row exercises `max(hardCap, round) + 1` (finding 1).
3. **The refusal message's cap figure, now `grantedCap`.** Tests that assert the refusal text: the row at `circling_test.go:519` (latest 5, cap 4, granted 1) still matches through the fake. Covered.
4. **Cap prose.**
   - Covered: the help text at `circling.go:728`, the `--extra-round` help at `circling.go:739-741` (it says "the raised cap" with no number), the flag usage at `circling.go:750`, the arbiter stencil at line 132, `shedarbiter/rulings.go:49` and `docs/overview.md:1835-1838`.
   - Checked, and none states the size of the raise: `contracts/specs/loom-run-calls-spec.md:110-111,132,159`, `contracts/orchrole/orch-role.md:187`, `arbiterstop/doc.go:15`, `shedarbiter/doc.go:83`, `dobbyengine/autonomyfold.go:159`, and the `ErrInScopeCause` text and `RecordInScopeContinue` doc in `shedadapters/circling.go:42-43,104`.
   - The bouncer decide-capped fragment has no grant wording. Not affected.
   - Left wrong: the sites that state the fresh-grant rule without its carried-grant exception (finding 2).
5. **The rule that a carried grant is one whose digest does not match.** It agrees with `escalationfacts.go:115-123` (`GrantCarried`) at the latest round. The two differ only in which round's record they hash, and they coincide at the granted round. Covered.
6. **PATTERN.** No entry names the grant, and the directive declares no PATTERN change. Nothing to land.
7. **Commit messages.** There are no `Pattern-Departure:` or `Loosened-Check:` trailers. The test change in `TestRecordHardCapGrant` swaps one assertion for an equivalent one, so it loosens nothing.

**Findings**

1. **LOW, consistency.** Location: `internal/loomcli/circling_test.go:77-78` and `:111`.
   - The comment says each grant "raises the cap by one more round", and the stub returns `hardCap + f.granted + f.grants`. Both describe the old rule, which the diff replaced.
   - A loomcli row with a grant recorded past the cap (latest 4, hardCap 3, `extraRound`) would be refused under the fake but would pass under the real `GrantedHardCap`. The verb's honouring of such a grant therefore goes untested at its own surface.
   - Evidence: `circling_test.go:78`, `circling_test.go:111`, `capgrant.go:83-98`.
2. **MEDIUM, consistency.** Location: `docs/overview.md:1836-1837`, plus the prose the diff changed in `internal/loomcli/circling.go:728`, `internal/arbiterstop/budget.go:21`, `internal/shedadapters/bouncer.go:1358`, `internal/shedadapters/doc.go:209-210` and the `internal/shedadapters/capgrant.go:2-3` header.
   - Each states without condition that the grant raises the cap past the granted round, or to one past the later of the cap and the granted round, so that the round after the granted one runs.
   - The code gives a carried grant only `hardCap + 1` (`capgrant.go:89-93`). That cap can sit at or below the granted round number, so the stated rule is false for the carried case that the code and the change description both name.
   - Only the `GrantedHardCap` doc itself (`capgrant.go:81-82`) states the exception.
   - Evidence: `docs/overview.md:1836`, `circling.go:728`, `budget.go:21`, `bouncer.go:1358`, `capgrant.go:89-93`.

**Tool calls**
- A grep of contracts, docs and internal for grant and extra-round wording, to find prose readers of the changed rule outside the manifest.
- A grep of stencils, specs and `PATTERN.md` for grant wording, to cover rule documents and stencils the manifest did not read.
- Reads of the bouncer decide-capped fragment, `orch-role.md:183-190` and `circling.go:736-745`, to check the remaining prose sites the greps surfaced.

I created no throwaway repositories.
