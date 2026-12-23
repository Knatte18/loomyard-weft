---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: tools/deploy/signeddeploy.go#installAndSign
    summary: "A signing deploy into a Go bin directory that does not exist yet fails after a green gate with the plugins already synced, since copyExecutable creates no directory where go build -o did."
    fix: "In installAndSign, before the syncPlugins call, create the directory with os.MkdirAll(d.destDir, 0o755) and return its error wrapped as a failure that installed nothing. In tools/deploy/signeddeploy_test.go, remove the os.MkdirAll(f.deploy.destDir, 0o755) block from newDeployFixture and correct its comment, which promises an empty bin directory. Unverified: the last step of TestSignedDeploy_InstallsAndSignsOnlyAfterAGreenReleaseGate writes an old lym through writeFile, which makes the directory, so that step does not reach the case; to cover it, let the green step run with lymInstalled false, and keep the check that an installed lym runs the gate in the two steps before it."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: tools/deploy/signeddeploy.go#run
    summary: "The red-gate message tells the operator to remove the installed lym, which breaks every session whose hooks call lym, and leaves the machine with no lym at all when the next gate is red; it is also printed when no lym was installed."
    fix: "In run, build the clause about an installed lym that cannot run the gate only when gateLym == dest. Replace the instruction to remove the file with one that can be undone: with no session or run at work on this machine, move <dest> aside to <dest>.old, deploy again so that the newly built lym runs the gate, and move it back if that deploy installs nothing. Update the sentence of _lym/landing/summary.md that says the error tells the operator to remove that binary."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: tools/deploy/signeddeploy.go#runReleaseGate
    summary: "With no lym installed, the gate can start a farm listener from the temporary build directory; the deploy deletes that directory, and the listener then never notices a replaced binary."
    fix: "When the built lym runs the gate, pass --host local to the gate call, so gateHost returns local and internal/gatecli/run.go starts no farm listener. Let run tell the releaseGate function which case it is, for example by adding the extra argument in the closure when the lym it is given is not the installed one. State in tools/deploy/doc.go and docs/gate-farm.md that this call runs on this machine. Unverified: how --host local behaves on a machine that keeps the hub's language row off itself."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/adoptcli/deploy.go#deployStale
    summary: "A deploy whose HEAD moved now exits 0 with the old lym still installed, and lym adopt reads that exit as a completed deploy and goes on under the old lym."
    fix: "Keep the exit code, since batten's Land row would halt on another one. In deployStale, after RunDeploy succeeds, call deps.DeployState() again; when it still reports Behind, return a warning that the deploy installed nothing because the prime's head moved, with the way forward to run the landing deploy in the prime before any run goes on. A second read that fails is the same warning as the first read's. In internal/adoptcli/adopt_test.go the fake DeployState returns w.deploy unchanged, so have the fake RunDeploy clear w.deploy.Behind on success, and assert the warning in the row RootDeploysALymOlderThanThePrimesHeadAfterTheAdoptWrite's neighbourhood as one row whose fake leaves Behind set."
  - id: F5
    severity: LOW
    class: design
    origin: handler
    location: tools/deploy/signeddeploy.go#run
    summary: "A built lym with no revision stamp, as under -buildvcs=false in GOFLAGS, is refused only after the install, which leaves the machine on an unsigned lym although the fact is known before it."
    fix: "Move the two builtRevision checks of signRelease in tools/deploy/release.go into a function of their own that takes the built binary's path and the commit, and call it in run after checkUnmoved passes and before installAndSign, wrapping its error as \"nothing was installed and no release is written\". Word its messages for the built lym in place of the installed one. Remove builtRevision from releaseInput and the stamp read from writeRelease, since the installed file is a copy of the checked one, and move the stamp rows of TestSignRelease to the new function, leaving their expected texts as they are. Unverified: that the moved rows still fail once the check is broken."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: tools/deploy/signeddeploy.go#installAndSign
    summary: "Errors between the green gate and the signing do not say what changed on the machine: a failed lock or hub read installed nothing, and a failed plugin sync or copy leaves the plugins changed beside the old lym."
    fix: "In installAndSign, wrap the errors of HoldDeployLock and readHubFarms with \"nothing was installed and no release is written\", the error of syncPlugins with \"the plugins may be partly synced, lym is not installed and no release is written\", and the error of installBinary with \"the plugins are synced, lym is not installed and no release is written\". End each with \"way forward: fix the cause, then deploy again\"."
  - id: F7
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: pattern/PATTERN-test-speed.md:17
    summary: "Seven texts still place the release gate only before the signing, and some add only that a failure signs none, though it now precedes the install and a failure installs nothing."
    fix: "Say that the deploy runs the gate before it installs anything, and that a failed call installs and signs nothing where the failure is described, in: pattern/PATTERN-test-speed.md:17, docs/benchmarks/running-tests.md:42, internal/gateslot/template.yaml:39, internal/gateslot/tiers.go:202-203, internal/gateslot/keynames.go:145, internal/gateslot/doc.go:212 and internal/farmlive/doc.go:7."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmchoice.go#failPlacement
    summary: "The deploy lock is now free while a deploy builds and tests, but a failing farm call still reports that no production deploy is running, and netstate still calls it the lock a running deploy holds."
    fix: "In failPlacement, word the text for a refusal that is not deploying as: no production deploy is installing and signing on this machine; keep the rest of the sentence, and correct the comment above failPlacement and any test in internal/gatecli that asserts the old words. In internal/netstate/netstate.go (the file header, DeployLockPath and DeployRunning) and internal/netstate/doc.go, say the lock is held while a production deploy that signs releases installs and signs."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmdoc.go:243
    summary: "The text says the deploy signs the release of this machine's own lym once the call passes, but it signs the newly built lym, not the installed one the peers refuse."
    fix: "In internal/gatecli/farmdoc.go lines 243-245, say that every listed peer lacks only a release of the installed lym, and that the call's pass lets the deploy install and sign a newer lym, whose release the listeners then carry to the peers. In internal/gatecli/farmchoice.go placeTier, reword the printed cause the same way: every listed peer lacks only a release of this machine's lym, and the call's pass lets this machine sign a newer one; correct any test that asserts the old words."
---

The new order does what the board entry asks. The build, the gate and the moved-`HEAD` check all come before the first change to the machine, and the lock is taken just before the install.
`lym gate test --tier 1 ./tools/deploy` passed: 22 tests, none skipped.

The focus questions settle as follows.

- **Which `lym` the tests use:** the new commit's.
  `tier5` sets `prebuilt_lym`, `PrebuildLym` builds `<root>/cmd/lym`, a farm attempt builds it from the tree it was sent, and `lymbin` builds from the module root otherwise.
- **Listener and config:** the installed `lym` changes neither.
  `lym gate test` calls no reconcile, and the listener drains on a replaced binary, which the gate call does not cause.
  F3 covers the case with no `lym` installed.
- **Other calls during the gate:** a farm serves them as usual when the installed `lym` has a release.
  When it has none, they no longer wait for one during the gate, which follows from holding the lock only from the install. F8 covers the message.
- **The installed binary:** a byte copy of the built one, with mode 0755, from the same `buildCommand`.
  The build directory lies in the process's own `lymtemp` run directory, and only that directory is removed.
- **No key and `-dev`:** same steps and output.
  Only early failures moved: the destination and the key are now resolved before the plugin sync.

### [MEDIUM] A missing Go bin directory fails the deploy after the gate

**Location:** `tools/deploy/signeddeploy.go`, `installAndSign` and `copyExecutable`
**Issue:** `go build -o` creates a missing target directory (`cmd/go/internal/work/exec.go`, "make target directory"), so the old deploy worked on a machine with no `~/go/bin`.
`copyExecutable` opens the file with `os.OpenFile`, which creates none.
`lymForGate` reads the missing file as no `lym` installed, so the whole gate runs and the plugins are replaced before the copy fails. A new deploy fails the same way.
The fixture creates the directory itself, which hides this.

### [MEDIUM] The way forward tells the operator to remove the installed `lym`

**Location:** `tools/deploy/signeddeploy.go`, the red-gate error in `run`
**Issue:** sessions call `lym` by name from their hooks, such as `lym creel hook-read claude` in `internal/shuttleengine/claudeengine/settings.go:120`, so removing it breaks every live session for the length of a build and a gate.
If that second gate is red, nothing is installed and the machine has no `lym`, which is worse than the state this change exists to avoid.
The board entry wants a failed gate to leave the old `lym` in place.
The clause is also printed when the built `lym` ran the gate, where the file it names does not exist.

### [LOW] A listener can outlive the temporary binary it runs from

**Location:** `tools/deploy/signeddeploy.go`, `runReleaseGate`
**Issue:** a gate call that may use the farm starts a detached listener from its own executable (`internal/gatecli/pair.go`, `startFarmListenerUnderStartLock`).
With no `lym` installed, that is the file in the build directory, which the deploy deletes.
The watcher then reads the failed stat as unchanged (`internal/selfexec/selfexec.go`, `changedTwice`), so a later install does not drain the listener.
After a green gate the installed copy has the same digest, so `replace-listener` leaves the listener running unless a connected farm awaits this release.
The severity is LOW because it needs a signing machine with the farm on and no `lym`, and the next signing deploy of another build ends the listener by its digest.

### [LOW] Adopt takes a deploy that installed nothing as done

**Location:** `internal/adoptcli/deploy.go`, `deployStale`
**Issue:** the moved-`HEAD` case used to leave the new `lym` installed, so its zero exit was true for adopt.
Now the old `lym` stays, and adopt reports the deploy and goes on, though the step exists so that no run goes on under a `lym` older than the code.
The severity is LOW because the prime's head must move while adopt's own deploy runs.
Batten's Land row needs no change: a landing that moved the head runs its own deploy.

### [LOW] An unstamped build is refused only after the install

**Location:** `tools/deploy/signeddeploy.go`, `run`
**Issue:** `signRelease` refuses a `lym` with no stamp or another commit's stamp, and it runs after the plugins and `lym` are installed.
That leaves the machine on a `lym` with no signed release, which is the state the board entry describes as wrong.
The built file already shows the stamp before the install.
The refusal for an unknown serial is different and may stay after it, since its way forward needs an installed `lym`.

### [LOW] Errors during the install do not state what changed

**Location:** `tools/deploy/signeddeploy.go`, `installAndSign`
**Issue:** the errors before and after this stretch say whether anything was installed; the four between them do not.
`MirrorFiles` clears a plugin's directory before it copies, so a failed sync can leave a plugin partly synced, and a failed copy leaves new plugins beside the old `lym`.

### [LOW] Texts that still place the gate only before the signing

**Location:** `pattern/PATTERN-test-speed.md:17` and the six other places the fix lists
**Issue:** the sentences are still true but leave out the new order.
The board entry asks for the texts that describe the order to be updated, and the diff corrected the same sentence elsewhere in `PATTERN-test-speed.md`.

### [LOW] A free deploy lock no longer means that no deploy runs

**Location:** `internal/gatecli/farmchoice.go`, `failPlacement`
**Issue:** `refusal.deploying` comes from the deploy lock, which a deploy now takes only after its gate has passed.
A call that fails during that gate, on a machine whose installed `lym` has no release, is told that no production deploy is running.
The comments in `internal/netstate` describe the old hold too.

### [LOW] The release a deploy signs is not the installed `lym`'s

**Location:** `internal/gatecli/farmdoc.go:243`
**Issue:** the peers refuse the installed `lym`, and the deploy signs the one it built.
The diff changed the next line of this text and corrected the same point in `docs/gate-farm.md`, but not here or in the cause `placeTier` prints.

## Rejected

- Exit code 0 on a moved `HEAD` as a defect of the deploy itself: the board entry sets the message and not the exit code, and a non-zero exit would halt the landing that called it. F4 fixes the one caller it misleads.
- The removed moved-`HEAD` rows and `releasesource_test.go` as a loosened check: the flow test holds the outcome, the commit, the plugin reference and the tracked files. Only the wording of a printed line is no longer asserted.
- No test that the lock is held during the install or that listeners start: the review base had none either, and a break there lands no wrong code and loses no data.
- Stale comments in `lymnet/farmcore/route.go`: the board entry leaves that package to another task.
- The dirty-tree check in `checkUnmoved` as unrequested scope: the plugins are now copied from the working tree after the gate, so the reordering forces it.
