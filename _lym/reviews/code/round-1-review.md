---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/rootdrive.go#rootDrive
    summary: Run from inside the target beam's own orch pane, the verb ends itself when BeamDown removes the orch strand, so the dobby stays live, the owner write never runs and nothing is reported
    fix: "In `rootDrive`, before `orchcli.BeamDown(target.Location)`, refuse when this process runs below the target beam's orch pane. The check exists only on the unexported `orchCLI` (`callerInPane`, wired to `proc.IsAncestor` at internal/orchcli/cli.go:350, used by `checkOrchAccount` in internal/orchcli/moveaccount.go:188). Export one function from orchcli, wired the way `BeamDown` wires its receiver through `wireHostCLI`, that loads the orch state's strand, finds it among `c.strands.Strands()` with `trackedStrand`, and reports `c.callerInPane(strand.PanePID)`; treat `reedengine.ErrNoSession` and an untracked strand as not in the pane. Return a refusal with a nil result when it reports true, worded: `lym beam root-drive: this command runs in the orch pane of <slug>, which the stop ends before the board write; way forward: run lym beam root-drive <slug> from a shell outside that pane, such as the prime's orch or a terminal`. Add the case to the `rootDriveCmd` Long refusal list and to the `# root-drive` section of internal/beamcli/doc.go. Unverified: the import path of the `proc` package, read only at its use in internal/orchcli/cli.go:350."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/rootdrive.go#judgeRootDrive
    summary: The identity the owner write needs is ensured only after BeamDown, so a machine whose config directory does not resolve gets the beam taken down and then refused, and that refusal omits the way back
    fix: "In `judgeRootDrive`, after `machinename.ReadIdentity()` (which succeeds with an empty id when no directory resolves, internal/machinename/machinename.go:62-67), call `boardengine.IdentityRefusal()` and return `fmt.Errorf(\"lym beam root-drive: %w\", err)` when it is non-nil, so the refusal comes before anything stops. Keep the later `EnsureIdentity` call in `rootDrive`."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/orchcli/stop.go#stopCmd
    summary: The `lym orch stop` help still says only an untracked or unrecorded strand reports removed false, while stopOrch now also reports it for a worktree with no reed session
    fix: "In the `stopCmd` Long string, after the sentence `An untracked or unrecorded strand reports removed: false rather than an error.` add `So does a worktree with no reed session.`"
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/beamcli/rootdrive_integration_test.go#TestRootDrive_HandsTheBeamsReleasedTaskToTheDobbyAbove
    summary: The board entry's test asks to show the dobby above starting the released task; the test asserts the prime dobby's Tasks view of t1 (parent the prime, owned here), the inputs of the start rule, and runs no start
    fix: "site not found — extend the test, after the root-drive call, to run the prime dobby's start step over the `prime` deps from `hubDobbyDeps` and assert that it starts t1, for example that t1's board status turns non-empty or that its run record appears under the prime. Unverified: whether `dobbyengine` exposes a start pass, or a spawn seam, that a tier-1 beamcli test can run without launching a real batten run; the fixer must find it. If none exists, keep the placement assertions and say in the test's doc comment that the start rule `released` in internal/dobbyengine/starts.go reads exactly these two fields."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The change description leaves out the behaviour change in orchcli's bring-down, which now treats a worktree with no reed session as having no orch strand, for `lym beam stop` and `lym orch stop` as well
    fix: "Under `## What it does` in _lym/landing/summary.md, add a bullet: `The orch bring-down, which lym beam stop, lym orch stop and the new verb share, now reads a worktree with no reed session as one with no orch strand to remove: it reports orch_removed false instead of failing.`"
---

The diff makes the change the board entry asks for: a `lym beam root-drive <slug>` verb that refuses before anything stops, takes the beam's orch and dobby down, then clears the owner and sets the root-driven mark in one owner write.
No finding blocks.

### [MEDIUM] root-drive ends itself when run from the beam's own orch pane

**Location:** internal/beamcli/rootdrive.go#rootDrive
**Issue:** `BeamDown` documents that removing the strand ends the orch's pane and every process below it, so a caller inside that pane ends there (internal/orchcli/stop.go:44-45).
The verb's help says it runs from any beam.
Typed as `! lym beam root-drive b` in b's own orch session, the verb dies in `stopOrch`.
The dobby end, the orch process end and the board write never run, so the beam is left self-driven with its dobby live and no orch, and nothing reports it.
`lym beam stop` shares the hazard, but for a stop a dead pane is most of the intended outcome; here the board write is lost.

### [LOW] identity ensured only after the stop

**Location:** internal/beamcli/rootdrive.go#judgeRootDrive
**Issue:** `judgeRootDrive` reads the identity with `machinename.ReadIdentity`, which succeeds with no config directory.
`EnsureIdentity` then fails after `BeamDown`, and its refusal omits `lym beam start <slug>` as the way back.
`boardengine.IdentityRefusal` exists to catch this without writing anything.

### [LOW] orch stop help not updated for the no-session case

**Location:** internal/orchcli/stop.go#stopCmd
**Issue:** The `stopOrch` doc comment now names the no-reed-session case, but the operator-facing Long text of `lym orch stop` does not.

### [LOW] the test shows the start's inputs, not a start

**Location:** internal/beamcli/rootdrive_integration_test.go#TestRootDrive_HandsTheBeamsReleasedTaskToTheDobbyAbove
**Issue:** The test reads t1 through the prime dobby's real `Tasks` seam and asserts its parent moves from b to the prime and that this machine owns it.
Those are exactly the fields `released` (internal/dobbyengine/starts.go:92-95) and the owned-elsewhere hold read, so the test covers the verb's contribution.
It still runs no start, which the board entry's Tests line asks for.
The lens rated this MEDIUM; I lowered it because the start rule is dobbyengine's own and the test pins every input the verb changes.

### [LOW] change description omits the orchcli change

**Location:** _lym/landing/summary.md
**Issue:** Commit d80e61df changes behaviour for `lym beam stop` and `lym orch stop` on a worktree with no reed session, and the change description does not say so.
The change is needed: the verb reaches `stopOrch`, and a beam whose session is gone would otherwise refuse.

## Focus verdicts

- Order and partial failure in rootdrive.go: refusals run before the stop, and the write runs only after a clean stop, so a failed stop or write leaves the beam self-driven with a way forward; in-flight runs are untouched. The two gaps are F1 and F2.
- Refusals: both required refusals are present (`OwnedElsewhere` on the beam's owner, `entry.RootDriven`), each naming a way forward. Not a defect.
- ownerplan.go and ownerset.go: the RootDrive case sits after the same lost check adopt's write passes, and writes `OwnerMachine` and `RootDriven`, the fields `RootDrivenBeams`, `Effective` and `AdoptSubject` read. Not a defect.
- orchcli/stop.go: `ErrNoSession` now yields removed false; existing callers only lose an error on a worktree with no session, where no strand can be live. Gaps are F3 and F5.
- The integration test: F4.
- Docs: README, overview, beamcli doc, boardengine doc and glossary name the verb; no other text says only `lym adopt` changes how a beam is driven. Comments follow scribe.

## Rejected

- Root-drive owner write records no hub event (lens:code-affected-set): the owner write records no entry event for adopt either, and the diff reuses that writer unchanged, so the gap is not introduced here.
