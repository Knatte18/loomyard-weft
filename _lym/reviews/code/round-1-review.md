---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:33
    summary: The doc's instruction on when to run the setup script still names only a package or toolchain change as a reason to run it again, though a reboot or a closed keeper window now leaves the farm down until it runs again.
    fix: "In docs/gate-farm.md lines 33-34, name a reboot and a closed `lymfarm SSH` window among the times to run the script again, for example: \"Copy the setup script to the farm machine and run it, and again after a reboot, after its `lymfarm SSH` window was closed, and after `gate.farm.packages` or `gate.farm.toolchains` changes and `lym gate farm pair` wrote it anew.\" In the long help of internal/gatecli/pair.go line 128, add the same reboot and closed-window cases to the sentence that starts \"Run that script once on the farm machine, and again after a change of\"."
  - id: F2
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: Commit b12117cd5 changes TestFarmPair so its root-destination refusal runs under the isolated ssh config, a change to an existing test that no goal point asks for, and the change description does not mention it.
    fix: "Keep the test change in internal/gatecli/pair_integration_linux_test.go:476-477. Under `## Tests` in _lym/landing/summary.md, add a sentence naming it: TestFarmPair's refusal of a root destination now runs under `isolatedSSH`, so the operator's own ssh config cannot change how `ssh -G` resolves the destination, and the test still checks the refusal and that no token file is written. Whether that test failed on this machine without the change is unverified; state the reason only if the run's gate output shows it."
  - id: F3
    severity: NIT
    class: consistency
    origin: handler
    location: internal/gatecli/farmssh.go:178
    summary: The farmSetupTitle doc comment reads as if the setup script creates the logon task, though only an earlier setup registered it and the script now removes it.
    fix: "Replace the two comment lines above `const farmSetupTitle` in internal/gatecli/farmssh.go with: \"// farmSetupTitle names the setup script's keeper window and firewall rule on the farm machine,\" and \"// and the logon task an earlier setup registered, which the script now removes.\""
---

### [LOW] The doc's run-again instruction omits a reboot and a closed window

**Location:** `docs/gate-farm.md:33`, and `internal/gatecli/pair.go:128` (the long help)
**Issue:** `docs/gate-farm.md:33-34` tells the operator to run the script "once, and again after `gate.farm.packages` or `gate.farm.toolchains` changes".
Now that nothing starts the farm at logon, the operator also has to run it again after every reboot and after closing the keeper window.
Lines 59-61 of the same doc say this, so the doc does not contradict the decision.
The instruction sentence still says that one run lasts.
The long help in `pair.go` has the same wording, with the reboot sentence beside it.

### [LOW] An unrequested test change is missing from the change description

**Location:** `_lym/landing/summary.md`, about `internal/gatecli/pair_integration_linux_test.go:476-477`
**Issue:** Commit b12117cd5 runs `TestFarmPair`'s root-destination refusal through `isolatedSSH` and `lymbin.RunWithEnv`.
No goal point of the decision record asks for this, and nothing else in the diff forces it.
The change is sound: the test still asserts a non-zero exit, the refusal text and that no token file is written, so nothing is loosened.
The issue is only that `## Tests` in the change description names `TestRenderFarmSetupScript` alone.

### [NIT] The farmSetupTitle comment reads as if the script creates the logon task

**Location:** `internal/gatecli/farmssh.go:178`
**Issue:** The comment reads "names what the setup script creates on the farm machine, its keeper window and firewall rule, and the logon task an earlier setup registered".
A reader can parse the logon task as something the script creates.
After this change the script only removes that task.

## Rejected

- Merge danger `two-way` (handler): step 9 removes scheduled tasks on the farm machine, but a revert brings back the old step 9, which registers the logon task again on the next run. The change alters no record or board format, config meaning or outward push, so `two-way` and blast radius `farm` hold.
- Batch quoting of step 9 (handler): the `-Command` string holds no `%`, `!`, `^` or inner `"`, so `|`, `'`, `(`, `)` and `-or` reach PowerShell as written. `{script}` renders to `lymfarm-setup.cmd` in its two uses, and `TestRenderFarmSetupScript` checks that no placeholder is left. Not a defect.
- `Root-Cause:` trailer on b87326d57 (handler): it names step 9's at-logon registration, which the diff removes. It names the defect, not a symptom.
- The decision record's four bullets (handler): the diff makes each change, as code-scope's trace shows. There is one script, it registers no task, step 9 removes earlier tasks and names each one, and `docs/gate-farm.md:59-61` says the farm runs only while the window is open and that a reboot leaves it down.
