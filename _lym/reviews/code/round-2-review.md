---
verdict: BLOCKING
findings:
  - id: F9
    severity: BLOCKING
    class: design
    location: internal/tenting/tenting.go#Line
    summary: "Gate tier commands and build steps still go through Confinement.Line with no env, so the variables the gate itself sets for a tier (GOFLAGS from gateslot.TierEnv and HolderEnv with the test-cache-off flag, -p and -trimpath, the LYM_GATE_TEST_PID run marker, LYM_GATE_SLOT, the build-server switches and the env module's entries) stay on the outer shell and tenter drops every one its policy does not keep. The broken sites are internal/gaterun/child_unix.go:36-39 (NewShellChild), reached from gaterun/command.go:101, gatecli/build.go:130 and gatecli/redfirstcheckout.go:314. A tier that must start its tests can then serve go's cached pass, the process cap (gaterun/processcap.go, which counts processes whose environment carries the marker) sees none of the tier's processes, and a nested gate loses the marker run.go:236-243 reads. The diff re-sets these variables inside tenter for card lines, drift steps and rename checks, while internal/shuttleengine/doc.go's new paragraph leaves the gate's own variables to the shared _tenter policy (farmattempt.go:420 carries GOFLAGS and the marker to the farm for the same reason)."
    fix: "Render the gate's own variables inside tenter, as the other call sites already do. (1) In internal/gaterun/child_unix.go, change NewShellChild to NewShellChild(ctx context.Context, command string, confinement tenting.Confinement, inside []string) and build the line with confinement.LineWithEnv(shell.Posix(), command, inside). Give child_windows.go the same signature, ignoring inside. (2) Add an `Inside []string` field to gaterun.Command (command.go), documented as the entries of Env that lym set and that must reach the line inside tenter, and pass it at command.go:101. (3) In gatecli/tierrun.go runCommandStep, set Inside to slices.Concat(request.hubEnv.Entries(), renderTierEnv(run.tier), gateslot.HolderVars(step.env)) plus the step.env entry that opens with enclosingGateEnv+\"=\" and each proc.BuildServerOffEnv entry (Name+\"=\"+Value). gateslot.HolderVars already picks GOFLAGS and gateslot.InheritEnv out of an env list. (4) In gatecli/build.go:130 and gatecli/redfirstcheckout.go:314, pass the same set built from cmd.Env's sources: hubEnv entries, renderBuildEnv(step), HolderVars of the holder env, and the build-server switches. (5) In internal/shuttleengine/doc.go, reword the sentence so the gate's tier commands and build steps join the list of sites whose lym-set variables are set again inside tenter, leaving only a tier's other inherited variables to the policy. Do the same in the CodeRunConfinement paragraph of internal/gatecli/doc.go. (6) Add a row to TestRunCommand (or the nearest gaterun test that runs a real shell) with a stub tenter that runs `env -i PATH=\"$PATH\"` before its program, as cardverify's runner_test does, asserting the line sees GOFLAGS and the marker. Unverified: that every call of NewShellChild is one of the three listed; grep for NewShellChild across internal/ before changing the signature."
  - id: F10
    severity: LOW
    class: design
    carries: F1
    location: internal/gatecli/tenting.go#codeRunConfinement
    summary: "A plain worktree's call now confines its own root, and the base checkout keeps the worktree's placeholder for the reason the fixer gave. But the one check start runs from the worktree root, while red-first's tier runs start in the checkout under lym's temp root (internal/gatecli/redfirstcheckout.go:137-181). A _tenter policy without the temp-root grant that internal/gatecli/doc.go now asks for passes the check, and then each tier run fails inside tenter. red-first then reports an unjudged run that exited before any test ran, with no tenter cause or approve line."
    fix: "In internal/gatecli/redfirstcheckout.go checkoutRedFirstCall.run, once linkPackages has returned and before the tier loop, when c.request.run.confinement.Tenter is not empty, call c.request.run.confinement.Check(checkout), the exported tenting.Confinement method. On an error, return output.Err(out, fmt.Sprintf(\"%s: %v, so the base's checkout under lym's temp root runs no test; way forward: grant that root in the hub's _tenter policy and approve it with %s, then re-run the same command\", redFirstVerb, err, c.request.run.confinement.ApproveLine())). Add the tenting import, keep the worktree placeholder unchanged, and log a non-empty Check.NotEnforced as codeRunConfinement does. Unverified: whether tenter refuses a start whose working directory its grants do not cover, or starts it and denies the reads; the extra check catches the first case only."
  - id: F11
    severity: LOW
    class: design
    carries: F7
    location: internal/shuttleengine/tenter.go#codeRunConfinement
    summary: "The ruling on F7 (arbiter-r1-ee6ce5 and parent-802753) asks for option (a): state in the CodeRunConfinement doc and in internal/shuttleengine/doc.go that without tenter's namespaces layer a timeout or cancel leaves the wrapped program's process group running. Neither doc says so. CodeRunConfinement's doc says only that such a start is logged at Warn, and the new paragraph in internal/shuttleengine/doc.go does not mention it."
    fix: "Add one sentence to the CodeRunConfinement doc comment in internal/shuttleengine/tenter.go, after the Warn sentence, and the same sentence to the CodeRunConfinement paragraph of internal/shuttleengine/doc.go, after its fall-back sentence. The sentence states that without tenter's namespaces layer, tenter starts the program in a process group of its own, so a timeout or cancel that kills the caller's shell leaves that group running. Refuse nothing, per the ruling."
prior:
  - id: F1
    status: open
    answer: "The fixer's case for keeping the worktree placeholder holds: the checkout holds no .git, and its packages link from the worktree. The check start still names the worktree and not the tree the tier runs in, so F10 carries that part at LOW."
  - id: F2
    status: resolved
    answer: "Card lines, drift steps and rename checks now set lym's variables inside tenter through LineWithEnv, and the stub-tenter tests in cardverify, driftengine and languageconfig pin it. The gate's own tier and build env, which F2 did not name, is raised as F9."
  - id: F3
    status: resolved
  - id: F4
    status: resolved
    answer: "RunCapture resolves the tenter once, before WriteCapture and backUpBaseline, and hands runStep a fixed reader, so one capture makes one check start. A refusal leaves the baseline in place under a failed record. Drift-Baseline captures again on a failed record (baseline.go:113-119), so no baseline is lost."
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: open
    answer: Ruled in scope with option (a); the docs do not carry it yet, so F11 carries it as design.
  - id: F8
    status: resolved
---

### [BLOCKING] The gate's own tier variables do not reach a tier command inside tenter

**Location:** `internal/tenting/tenting.go#Line`, with the broken sites at `internal/gaterun/child_unix.go:36`, `internal/gaterun/command.go:101`, `internal/gatecli/build.go:130` and `internal/gatecli/redfirstcheckout.go:314`.

**Issue:** `NewShellChild` wraps a tier command with `confinement.Line`, which sets no variable inside tenter.
Every variable the gate builds for that command stays in `cmd.Env`, which reaches only tenter itself.
tenter passes on only the variables its policy keeps, as this diff's own docs say.
That includes `GOFLAGS`, which `gateslot.TierEnv` opens with the test-cache-off flag or the tier's cache key, and to which `HolderEnv` adds `-p` and `-trimpath`.
It also includes the `LYM_GATE_TEST_PID` marker, `LYM_GATE_SLOT`, the build-server switches and the env module's entries.
Under a policy that does not keep them:

- a no-carry, manual or billed tier that must start its tests can report go's cached pass;
- the process cap lists processes by the marker in their environment, so it counts none of the tier's processes;
- a `lym gate test` nested in a tier does not see the marker that `run.go:236-243` reads.

The diff fixes exactly this for card lines, drift steps and rename checks.
`farmattempt.go:420` carries `GOFLAGS` and the marker to the farm for the same reason.
For the gate, though, the new `shuttleengine` doc paragraph hands these variables to the one `_tenter` policy the sessions share.
The task now makes that confinement mandatory whenever the switch is on.

### [LOW] The red-first base checkout runs where no check start looked

**Location:** `internal/gatecli/tenting.go#codeRunConfinement`, with the fix at `internal/gatecli/redfirstcheckout.go:150-181`.

**Issue:** The plain-worktree half of F1 is fixed.
For the base checkout, the placeholder stays the worktree, and that is sound.
But the one check start runs from the worktree root, so it cannot see whether the policy grants the temp-root checkout that the tier runs start in.
The new gatecli doc asks the operator for that grant.
When the grant is missing, the call passes the check and then fails each tier run inside tenter.
red-first reports this as an unjudged run, without tenter's cause or approve line.

### [LOW] The ruled note on the namespaces layer is not in the docs

**Location:** `internal/shuttleengine/tenter.go#codeRunConfinement`

**Issue:** Both rulings on F7 pick option (a), a documented gap.
Neither the `CodeRunConfinement` doc nor `internal/shuttleengine/doc.go` states that a timeout or cancel leaves the wrapped program's process group running when tenter lacks its namespaces layer.

## Rejected

- Drift `RunCapture` (focus 3): with a confinement that cannot be resolved, the capture writes a failed record of this process and leaves the baseline and its metadata in place, with no backup made. One capture makes one check start. Not a defect.
- A Confine error in a detached capture reaches the caller through `FailedCaptureError`. The text holds the tenter cause with its way forward, then the generic re-capture step. The order still reads as fix first, then capture again. At most a LOW, so this incremental round does not raise it.
- Refusal texts (focus 4): with no tenter, `CodeRunConfinement` names installing it or turning `shuttle.tenting` off. A refused start uses the shared approve line from `checkStart`. A config error keeps the way forward it names itself. The rename refusal carries `ErrRenameCheckUnconfined` and ends with tenter's way forward, and the master stencil names the new cause. The hardener's deploy refusal reads `deploy the .dev-bin lym: deploy the .dev-bin lym: …`, because `hardenshed` and `hardencli` both add the prefix. That is a NIT, below this round's bar.
- Unconfined form (focus 2): `LineWithEnv` returns the line unchanged for the zero Confinement. The drift and rename runners keep the environment they built before. Names are checked against the POSIX name pattern before they enter the line unquoted, and each value expands from the outer shell's environment, so no value is quoted into a log. The tier env question is F9.
- Wiring tests (focus 6): the gate refusal and the hardener deploy are now pinned. No test would fail if one of these dropped `Confine`: the drift wirings (`driftcli`, `loomcli`), the rename runner wirings (`loomcli`, `webstercli`), `gatecli`'s card-verify runner, or `websterengine.RecordBatch`'s re-run. That gap is MEDIUM at most, and this incremental round raises only BLOCKING findings.
- Merge danger (focus 7): `one-way` matches the change in what `shuttle.tenting` means, and `runs` covers the gate, drift, card verify, rename checks and the hardener deploy. No finding.
