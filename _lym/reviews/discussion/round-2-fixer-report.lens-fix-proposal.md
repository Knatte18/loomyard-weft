```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged the reviewer proposals the fixer carried out (F19 a, F20 with F23, F21, F22, F24, F25). I found two problems.

Proposals checked, by finding:
- F19, option (a): hub-facts stand-in plus a contract test. One finding below.
- F20 and F23: ports stay parked until a boot after both the revoke and the drop-in's root step. I found no case where it goes wrong:
  - A revoke after the drop-in's root step is freed by the next boot.
  - On an older root step, an entry stays parked until the new revision file exists, because nothing wrote that file before.
  - An earlier build's entry is freed after the drop-in's root step and a reboot.
  - A rerun of a root step only parks a port longer.
  - A narrowing approval parks the dropped hub's port; the hub gets a new port if added back.
- F21: the default port is 2222 only in WSL. I found no case where it goes wrong. A non-WSL machine with its own `Port` line in its main config still gets port 22 added, not a lockout.
- F22: splitting the test support into a plain package and a starter package. No case found. Today's `internal/testkit/farmkit` and `releasekit` import neither `os/exec` nor `lymbin`, so the plain package can keep the ban.
- F24: tagged peers refused, the systemd citation, and the unobserved port proxy. One finding below.
- F25: expiry keeps the key. No case found; it matches the cap rule and D12's Bound.

Findings:

1. MEDIUM. D10 Bound: "Where it cannot, the task shows netsh's refusal in the `lymfarm SSH` window".
   - The case: the logon task cannot elevate without a prompt. That is the open question the review names (F24). Task Scheduler then fails to start the task at all, so the window never opens and no netsh runs.
   - Even when the task does run, D10 says only that the task opens the window and points the ports. Nothing makes netsh's output appear in that window, whose process keeps the distribution running.
   - So in the case the sentence is written for, the operator may see nothing and never learn to run `lym-farm-setup.cmd` again.
   - Evidence: the D10 body says "The task opens the minimized `lymfarm SSH` window that keeps the distribution running, points the SSH port and the discovery port …". The Rationale says "That such a task sets the port proxy with no prompt is inferred from those pages, not observed".
   - What would hold: name a sign the operator sees in every case, such as a hub's farm call reporting the farm unreachable, or a log the task writes before it runs netsh.

2. LOW. D3's new hub-facts contract test: "lym's reader and the stand-in, given that hub's origin and settings, return the same hub facts".
   - The stand-in "returns the hub facts a test gives it", so the stand-in side of the comparison is an echo of the test's own input. The test checks lym's reader on one `hubforge` hub, and nothing ties the stand-in to it.
   - Module tests can still give facts lym's reader never produces, and no test catches it. Examples: a hub with `gate.farm.enabled` off, an empty origin, or an origin that still holds credentials, which `StripOriginCredentials` removes.
   - Evidence: D3's added sentences, and the module-wide rule in `pattern/PATTERN-test-stand-ins.md:3`: "A test never uses made-up data or behaviour that simulates another module of this repository."
   - What would hold: have the contract test run every fact set the module tests give the stand-in through lym's reader over a `hubforge` hub, or take option (b).

Outside my lens: the D8 refusal the fixer added names only a reboot when no port is free. On a machine whose drop-in root step has not run, a reboot frees nothing, so that refusal also needs to name the root step. The fix-way-forward lens owns this. Also, the PATTERN-test-stand-ins bullet was shortened from "move the test there" to "test there", which reads less clearly.

No throwaway repository created.

Tool calls:
- One grep of `internal/testkit/farmkit` and `internal/testkit/releasekit` for `os/exec` or `lymbin`, to test F22's case. My context did not show those kits' imports.
