```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal decisions and checked each decision for a change that builds it.

**Decisions** (from the decision record's `## Goal`; the record has no `Added after Discussion` entries):
- **G1:** `lym gate farm start` sends the caller's farm build before it starts the server, when the installed build differs and the farm did not refuse it.
- **G2:** The hub keeps only the farm builds still in use (the current one and any a connected farm runs) and removes the rest.

**Per change:**
1. Start script fetches first and installs in `startScriptRun`, with the `record` and `lock` values in `renderStartScript` (`internal/gatecli/pair.go`). Covers the refused check, the installed-digest compare, `unlocked`, `install_fetched`, the extracted `fetch`, and the later fetch made conditional on `tried`. Traces to G1.
2. `probe` now returns 0, 1 or 2, and the new `probe_or_stop` handles the stop (`pair.go`). Forced by change 1, so that a fetched build whose probe fails on the machine falls back instead of stopping.
3. `pruneFarmServers` and `farmServerKeepPrefix` (`pair.go`), plus `keepFarmServer` using that prefix. Traces to G2.
4. The `inUse` list and the prune call in `startFarmOverSSH` (`internal/gatecli/farmssh.go`). Traces to G2.
5. Doc and help text: the `farmStartCmd` and `farmPairCmd` `Long` texts, the `startFarmOverSSH` and `startScriptRun` doc comments, `farmdoc.go`, and `docs/gate-farm.md`. Forced by changes 1–4, which made them stale.
6. `TestPruneFarmServersKeepsOnlyTheBuildsInUse` (`farm_test.go`). Forced by change 3, as its test.
7. `TestStartScript/AnInstalledServerOfAnotherBuildTakesTheHubsBuildUnlessTheFarmRefusedIt` (`pair_integration_linux_test.go:298-328`). Forced by change 1, as its test.
8. The `ABootstrapAnswerOfAnotherDigestIsDeletedAndNeverExecuted` assertion now admits the lock file (`pair_integration_linux_test.go:343-351`). Forced by change 1, because the script now takes the lock before fetching. The `Loosened-Check:` trailer explains it.
9. `TestFarmPair` now runs the root-destination refusal under `isolatedSSH` and `lymbin.RunWithEnv` (`pair_integration_linux_test.go`, hunk at about line 511; commit f692619c6). Traces to no decision. Nothing in the diff changes the root refusal or ssh resolution, so no traced change forces it. No `Pattern-Departure:` trailer explains it; the commit message says only "fix: run the root-destination refusal check under the isolated ssh".

**Per decision:**
- G1 is built by changes 1 and 2, with 5, 7 and 8 forced by them.
- G2 is built by changes 3 and 4, with 5 and 6 forced by them.

**Findings:**

- **LOW, class `scope`.** Location: `internal/gatecli/pair_integration_linux_test.go`, the `TestFarmPair` hunk at about line 511 (commit f692619c6).
  - The change switches the root-destination refusal check to an isolated ssh with `lymbin.RunWithEnv`. Neither Goal point asks for this.
  - No change in the diff forces it either: pair.go's root refusal and ssh target resolution are untouched.
  - Evidence: the diff hunk in `002-internal-gatecli.diff` (`TestFarmPair`), and the `git log` entry for f692619c6, whose message carries no trailer.
  - Fix: drop the commit from this branch and file it as its own task. If it fixes a test this task's gate needed green, the commit message should say why the change is needed here.

I made no tool calls and created no throwaway repositories.
