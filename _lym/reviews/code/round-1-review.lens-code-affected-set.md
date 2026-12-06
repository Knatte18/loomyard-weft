```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. I traced each changed output, message and behaviour to everything that reads or describes it.

**Per change, the set found and whether it is covered:**

1. **Step 9 of `farmSetupScript`: no logon registration, and earlier tasks are unregistered** (`internal/gatecli/farmssh.go:255-258`).
   - Doc comment of the const (`farmssh.go:188-192`): covered.
   - Script header lines (`farmssh.go:210-211`): covered.
   - `farmdoc.go` pair doc (diff hunk `farmdoc.go:36-38`): covered.
   - `pair.go` long help (`pair.go:131-133`): covered.
   - `docs/gate-farm.md:54-55`: covered.
   - `TestRenderFarmSetupScript` (`farm_test.go:552-563`): covered.
   - `PATTERN-gate-farm` and its background: they state no logon behaviour (`pattern/PATTERN-gate-farm.md:8,25`), so nothing to update.
   - A repo-wide search for `logon` / `every logon` / `AtLogOn` outside `_lym` and `.lym` finds no other hit. `docs/overview.md` and `docs/research/gate/septim-farm-trial-2026-12-02.md` carry no logon or keeper claim.
2. **`auto` argument and `%~1` removed; `pause` always runs.** No reader is left: grep for `%~1` and `"auto"` in `internal/gatecli` finds nothing. Covered.
3. **New `{script}` placeholder filled from `lymdirs.FarmSetupScriptName`.**
   - The replacer is the only renderer (`farmssh.go:268`).
   - The placeholder-left check gains `{script}` (`farm_test.go:539`).
   - The other users of `FarmSetupScriptName` are `pair.go:265` and `pair_integration_linux_test.go:547`, and the change does not touch their behaviour. Covered.
4. **Closing `Ready` line and step 6 comment changed.** Nothing asserts the text of the `Ready` line. The `pair_integration_linux_test.go:552` assertion checks only the key, the port and the token. Covered.
5. **Text `pair` prints changed** (`pair.go:281-285`, now taking `farmSetupTitle`). The test at `pair_integration_linux_test.go:555` asserts only the prefix `"Run "+setupScript+" once on the farm machine"`, which still holds. Covered.
6. **New behaviour: the farm is down after a reboot until the script runs again.** The docs that tell the operator when to run the script are partly not covered (finding 1).
7. **`TestFarmPair` root refusal now runs under `isolatedSSH`** (`pair_integration_linux_test.go:476-477`). `isolatedSSH`'s doc (`:378-380`) and its other caller `sshHome` (`:403`) are unchanged and still correct. `lymbin.RunWithEnv` matches the call's shape (`lymbin.go:163`). Covered.
8. **Commit messages and departures:** neither commit in the range carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and no test check is widened. Declared PATTERN changes: the directive declares none. Nothing to raise.

**Findings:**

1. LOW, `consistency`, `docs/gate-farm.md:33`. The instruction "Copy the setup script to the farm machine and run it once, and again after `gate.farm.packages` or `gate.farm.toolchains` changes…" still lists only package and toolchain changes as reasons to rerun. Under the new behaviour the operator must also rerun the script after every reboot or after closing the keeper window. Lines 59-60 of the same doc now say so, but this sentence, which tells the operator when to run the script, still implies one run lasts. The same "once… and again after a change of…" wording stands in the `pair.go` long help (`pair.go:128`) and in the printed line `"Run %s once on the farm machine."` (`pair.go:282`). Both have the reboot sentence beside them, so they mislead less. Fix: name the reboot, and closing the window, among the times to run the script again, at `docs/gate-farm.md:33` and `pair.go:128`.

No throwaway repositories were created.

Tool calls:
- Repo-wide grep for logon, keeper and `auto` references, test assertions on the printed text and the setup script, and `PATTERN-gate-farm` lines. My context had no search beyond `internal/gatecli` and no PATTERN text.
- Read `pair_integration_linux_test.go:540-560`, the `pattern/PATTERN-gate-farm.md` background lines 20-40, and a docs listing for the farm. My context lacked the assertions on the printed text and the background file.
- Read `docs/gate-farm.md:30-80` and grepped `docs/overview.md` and the septim trial report. My context held only the diff hunk of `gate-farm.md`, not the text around it.
