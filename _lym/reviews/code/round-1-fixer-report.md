---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "Fixed as proposed, except that a tier with no test to run adds no own build: the proposed rule built such a tier too, so a build that judges nothing could fail the whole check."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The proposed farm sentence covered only the call's first run with a build step, so it left out the first run of a second step; the guide says the first run with each build step runs that step."
  - id: F9
    disposition: fixed
---

## What changed

- **F1.** `gatecore.OwnPackageTiers` takes `dependentsTier`, and `ownPackageTiers` passes the lowest declared tier of the hub's language.
  The card flag's help, the `gate.yaml` template and the `gatecli` package doc name that tier in place of tier0.
  Red-checked: with tier0 written back into the condition,
  `TestOwnPackageTiers/TheDependentsTierAndATierCoveringItStayWide` failed, narrowing tiers 1 and 3 beside 2.
- **F2 (fixed differently).** When some directory holds packages, `ensurePackages` runs the own build of each tier
  that has a test to run and lacks them.
  Both red-first guides and `redfirstdoc.go` say so.
  Red-checked in `TestTypeScriptRedFirstCallRun_RunsTheChangedTestFilesInACheckoutOfTheBase`:
  with the partial case returning at once, `ATiersOwnBuildRunsWhenOnlyAnotherTiersDirHoldsPackages` failed, running tier0 with no build;
  with the targets check removed, `ATierWithNoChangedTestFileRunsNoBuildOfItsOwn` failed, exiting 1 on the idle tier's build.
- **F3.** New tier1 test `TestScopeDerivations_LeaveEveryOtherLanguagesTierWhole` in `scopekind_integration_test.go`.
  It calls each shipped row's `derive` with a base over a hub's prime, then `computeScope`.
  Both facts the review left unverified were read by running it: every row returns no error,
  and with `keptTiers` in the Go derivation it failed, naming the shares given to the five other tiers.
  It is a new top-level test, so I ran `lym gate baseline raise` for `internal/gatecli` with that reason.
- **F4.** `CheckDirs` compares the builds again with unset dirs filled from the anchor.
  `checkBuildsAgree` says it compares dirs as written, so a hand-edited `gate.yaml` that no config write checks stays uncaught.
  Red-checked: with the second comparison emptied,
  `TestCheckDirs/ABuildWithNoDirThatDisagreesWithOneNamingTheAnchorIsRefused` failed with a nil error.
- **F5.** The importers' vet run takes `env`, `parallel` and `timeout_min` from `hubModuleTier`, and `vetStepRun` takes the tier.
  Red-checked: with tier0 written back, the new `TestPlanTierRuns` row failed, getting the python tier's `env`.
- **F6.** `buildWayForward` takes the key names, so the way forward names the builds that ran.
  No test asserts that wording.
- **F7.** `docs/dotnet-hub.md` speaks of each distinct build step, in its build, unused-imports and build-server paragraphs.
- **F8 (fixed differently).** `docs/gate-farm.md`, the `farmBuildStep` comment and both red-first guide paragraphs.
- **F9.** `docs/overview.md`.
- The change description now covers the F1, F2 and F5 behaviour, the new test and the test runs; `lym loom validate-description` passes.

Gate: `lym gate test --tier 1 --guards` passed over `internal/gatecore`, `internal/gateslot` and `internal/gatecli`,
and again over `internal/gatecli` after the self-check fixes.
The tests the farm skipped ran on this machine.

One departure from the commit discipline: I made all nine fixes together and ran one gate over the three packages,
then committed them by group, so no single commit was gated alone.

## Self-check

- fix-code-correctness, LOW, a tier with no test to run had its own build run (F2): fixed with my own change, merged with the next line.
- fix-proposal, MEDIUM, the same defect (F2): fixed with my own change, skipping a tier with no targets.
- fix-proposal, LOW, the farm sentence left out a second step's first run (F8): fixed as proposed.
- fix-code-consistency, MEDIUM, `gatecli/doc.go` still named tier0 for the batch key (F1): fixed as proposed.
- fix-code-consistency, MEDIUM, `redfirstdoc.go` lacked the partial-packages case (F2): fixed as proposed.
- fix-code-consistency, LOW, `docs/dotnet-hub.md` still said one build per call (F7): fixed as proposed.
- fix-code-consistency, LOW, `docs/dotnet-hub.md` still said `gate.build` alone checks a removal (F7): fixed as proposed.

Noted by a fork outside its lens and left alone, since it predates this fix:
the `--main-packages` text in `gatecli/doc.go` and in the `computeScope` docstring says "tier0's module",
while the code reads the module of the lowest tier of the hub's language when tier0 is of another one.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
