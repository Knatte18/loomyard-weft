```yaml
lens: code-affected-set
outcome: reported
```

**Lens code-affected-set:** for each change in the diff, find what else reads or describes it and check whether the diff leaves any of it wrong.

**Per change, the affected set and whether it is covered:**
- **`gatecli` `noTier0Refusal` (reworded `lym gate test` refusal).**
  - `tiers_test.go` exact row: covered.
  - `test_integration_test.go` row "a hub with no tier": covered, assertions tightened.
  - `planTierRuns` doc ("naming `lym config gate`: a hub with no tier0"): still true.
  - `gatecli/doc.go` refusal list: partly wrong (F1).
  - `contracts/stencils/burler/burler-template-fixer.md:45-46`, which tells a fixer what to do on this refusal: disagrees with the new text (F2).
  - No other reader of the old text: the grep for "declares no tier0" and "no gate has a tier to run" finds only `cmd/testtiming` and `gateslot.Tier0Parallel`, which are unrelated wording.
- **`gateslot` `Config.RequireTier0`, `Tier0SetCommand`, and the `Config.Gate` refusal text.**
  - Callers: `Gate`, `preflightGate`, `noTier0Refusal`. Covered.
  - Users of the `MeasureCall` and `TierList` text: `config_test.go` rows updated. No reader of the old text outside gateslot.
  - `gateslot/doc.go`: updated, and "Each refusal names `lym config gate`" still holds because `useRefusal` appends it.
  - `PATTERN-config-key-names`: the key is named in full through `tierKeyName`. The relative `tiers.tier0` inside the `--set` argument follows existing `--set` forms (`runlog.go:384`, `verifygate.go:636`). Not a violation.
- **`preflightshed` `Checks.Gate`, `gateReasonPrefix`, `gateFailure` and the check order.**
  - `NewPreflightWithChecks` doc, `preflightshed/doc.go` and `preflight_test.go`: covered.
  - `docs/overview.md:387` describes preflightshed generically and needs no change.
- **`shedrecipe` `Env.PreflightGate` and `preflightEntry`.**
  - The `Env` builders at `battencli/wire.go:1013`, `loomrecipe/firstsession.go:42` and `loomcli/landingdeps.go:761` leave it nil, which is inert and allowed.
  - `envkit` `nilLegal`: updated.
- **`loomcli` `preflightGate` wiring.**
  - Every loom recipe gets the check, including pawl, whose rows are Preflight, Record-Write, Beam-Up, Beam-Await, Finalize and Beam-Down (`docs/overview.md:921`).
  - Pawl's Finalize gate goes through `Config.Gate`, which refuses the same hub anyway, so the refusal fits. But the change description's reason, that every recipe holds agent rows running `lym gate test`, does not hold for pawl (F3).
- **`wiring.go` drift-closure rewrite.**
  - Only reader is `preflightDrift`. `filelength_test.go:48` holds wiring.go at 1706, and the file is 1706 lines at both base and HEAD. Covered.
- **Refusal rules (`PATTERN-refusal-way-forward`, `refusal-spec.md:25`).** The Preflight refusal states its way forward in its own words ("declare … with …; fix it with …"), which the spec allows. It names no denied form. Covered.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to land.
- **Commit messages and departures:** neither commit has a `Pattern-Departure:` trailer. The claims in both messages match the diff.

**Findings:**

- **F1. LOW, consistency.** `internal/gatecli/doc.go:243-244`: the package doc still says every refusal in its list, which includes "a hub with no `tier0`", "closes with a clause for a session that is not the prime: it takes none of the steps, reports status: FAILED and leaves them to the orch". The tier0 refusal now carries no such clause; it sends the session to its parent and leaves out the orch.
  - Evidence: `doc.go:240-248` as changed, and `internal/gatecli/tiers.go:368-374`, where `noTier0Refusal` does not append `roleClause`.
  - Fix: exempt the tier0 refusal from that "Every such refusal" sentence, or reword the sentence.
- **F2. LOW, consistency.** `contracts/stencils/burler/burler-template-fixer.md:45-49`: for a hub with no tier0 this stencil tells the burler fixer that the round has no gate. The fixer then runs a compile or vet check per changed package and names the refusal in its fixer-report's deferred section. The reworded refusal tells the same session to report status FAILED naming `gate.tiers.tier0` to its parent. The two routes now differ for the one role that meets this refusal most.
  - The old `roleClause` also said "reports status: FAILED", so the conflict existed before, but the diff reworded the refusal without bringing the two into line.
  - Evidence: stencil lines 45-49, and `internal/gatecli/tiers.go:372`.
- **F3. NIT, consistency.** `_lym/landing/summary.md`, Design decisions: the claim that the check runs for every loom recipe "because every recipe holds agent rows whose instructions run `lym gate test`" is false for pawl, which has no agent row.
  - The check is still correct for pawl, since its Finalize gate meets the same refusal through `Config.Gate`.
  - Evidence: `docs/overview.md:921` and `internal/gateslot/tiers.go:471-472`.

**Tool calls:**
1. Read `burler-template-fixer.md` 40-50, and grepped specs, docs and stencils for Preflight and tier0 wording: the context lacked the stencils and specs that describe the changed refusal and checks.
2. Grepped `PATTERN.md` for `config-key-names` and listed `RequireTier0`/`useRefusal` sites: the context lacked that rule's text and the callers outside the diff.
3. Read the rest of `burler-template-fixer.md` 50-58, grepped stencils for gate-refusal guidance, and grepped `config.go` for `useRefusal`/`RoleClause`: needed to compare the stencil's route with the refusal's.
4. Grepped `loom-status-spec.md` and `docs/overview.md` for Preflight: to find any doc listing Preflight's checks or the recipes that hold the row.

I created no throwaway repository.
