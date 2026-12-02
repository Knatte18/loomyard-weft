```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I list what outside the touched lines depends on it, and whether the diff leaves it right.

**Per-change set:**

1. **`runInvocations` now gets the raw `env`; each step carries its own env.**
   - Caller `runTierCommands` (`tierrun.go:240`): updated.
   - `runTierCopies` (`copies.go:95`) reaches it through `runTierCommands`: still correct.
   - The farm path builds its own env, `farmattempt.go:108`: not affected.
   - Existing tests call it at `testtargets_test.go:126` and `:218`: still correct.
   - Doc of `runTierCommands`, `tierrun.go:207,210`: **left wrong**. Line 210 says "Every command gets tierCommandEnv's environment."
   - Doc of `tierCommandEnv`, `tierrun.go:251`: **left wrong**. It says "the environment each command of run gets".
2. **`mustStartTests`, `numberedTierEnv` and `cachedCoveredTiers` added.**
   - `request.runsLive` (`run.go:172`) and `TierEnv`'s `NoCarry` handling (`pool.go:522`): consistent.
   - gatecli `doc.go`'s "Test result cache" section: covered by the new paragraph.
3. **The covering run sends packages of a covered caching tier to that tier's command.** This changes what `covers` and `test_cache` mean.
   - `template.yaml` `test_cache` text: covered.
   - `template.yaml` `covers` text, "(lower tier numbers its command runs anyway)": **left wrong**.
   - Field doc `gateslot/tiers.go:44`, "Covers lists lower tier numbers this tier's command runs anyway.": **left wrong**.
   - `gateslot/tiers.go:505`, "A covered tier runs inside the tier that covers it": still true, since the share runs inside the covering run.
   - `gateslot/doc.go:136`, the `test_cache` description: incomplete but not false.
   - `pattern/PATTERN-test-speed.md`, "A tier's command hands its packages to `go test` through `{test_targets}`… fills it with the packages holding a test of the tier": **left wrong** for a covering tier.
   - gatecli `doc.go:101-104`, the `{test_targets}` paragraph: still true together with the new paragraph at `:693-701`.
4. **New stderr line when every package goes to a covered tier.**
   - Asserted only by the new test.
   - The old "no package … holds a test" line is unchanged; it is asserted at `testtargets_test.go:103,109` and duplicated at `farmattempt.go:122`.
5. **`tierRun.coveredTiers` field set by `planTierRuns`.**
   - Read only by `cachedCoveredTiers` and `narrowedSteps`.
   - Guard and vet runs leave it nil (`tiers.go:255`, `vetStepRun`), as its doc says.
   - `tiers_test.go` plan tests construct `tierRun`s and compare them. I did not check whether any compares a whole struct that would now differ; it is a mechanical gate's subject anyway.
6. **Record `Command`** (`tierrun.go:457`) now joins the covered commands too. It is informational and no reader parses it: covered.
7. **New test `TestRunInvocationsCoveredTierShares`, declared `tiergate.Require(t, 0)`.** Rule document `pattern/PATTERN-test-speed.md` ("tier0 … offline, no spawn"; one tier, the lowest that fits) applies: **violated**, see finding 1.
8. **Commit messages.** The range has no trailers, and nothing calls for a `Pattern-Departure:`. The directive declares no PATTERN changes.

**Findings:**

1. **BLOCKING**, design. `internal/gatecli/testtargets_test.go:148`.
   - The new test is declared tier0 but spawns processes.
   - It drives `runInvocations`, which runs a platform shell through `gaterun.RunCommand` for each command (`tierrun.go:815`), and `tierTestTargets` lists packages with the go binary.
   - `pattern/PATTERN-test-speed.md`'s tier table says tier0 "needs nothing: offline, no spawn", and tier1 is the tier for subprocesses. The test therefore belongs to `tiergate.Require(t, 1)`.
   - The sibling `TestRunInvocationsTestTargets` at `:85` has the same fault, but it is outside the range.
   - Evidence: `pattern/PATTERN-test-speed.md`, the "Four tiers" table; `tierrun.go:815`.
2. **LOW**, consistency. `internal/gatecli/tierrun.go:210` and `:251`.
   - The docs of `runTierCommands` ("Every command gets tierCommandEnv's environment.") and `tierCommandEnv` ("the environment each command of run gets") are now false.
   - A covered share's step runs with `numberedTierEnv` of the covered tier (`tierrun.go:363`).
3. **LOW**, consistency. `internal/gateslot/template.yaml:10` and `internal/gateslot/tiers.go:44`.
   - `covers` is still described as "lower tier numbers its command runs anyway".
   - Under the split, the packages of a covered caching tier run under the covered tier's command, not the covering tier's (`tierrun.go:361-364`).
4. **LOW**, consistency. `pattern/PATTERN-test-speed.md`, "A tier's command hands its packages to `go test` through `{test_targets}`…".
   - The background says `{test_targets}` holds the packages holding a test of the tier.
   - For a covering tier, the split now takes the covered-only packages out of the tier's own `{test_targets}` (`tierrun.go:368`), and the diff leaves this text unchanged.

**Tool calls:**
- One grep across the repository for wording that describes `covers`, the covered and covering tiers, and the command env, plus spans of gatecli `doc.go`: the manifest held only the diff hunk of `doc.go`, not its surrounding sections.
- One grep for other docs on `test_cache` and the result cache, and for `PATTERN.md` entries: to find rule documents beyond those the manifest listed.
- One grep of gateslot `doc.go` and `tiers.go` for their `test_cache` and `covers` text: neither file's doc was in context.
- One read of the `gateslot/doc.go:130-145` and `gateslot/tiers.go:498-512` spans: to check the exact wording of the `test_cache` description and the `tiersRunBy` doc.

I created no throwaway repositories.
