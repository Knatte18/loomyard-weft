---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-affected-set
    location: internal/shellguard/readonly.go#lymReadOnlyAllowed
    summary: "The edit directive now orders the read-only answerer to run `lym loom output-paths`, and that session's shell guard refuses the verb."
    fix: "In internal/shellguard/readonly.go change the `\"loom\"` entry of `lymReadOnlyAllowed` to `{\"output-paths\", \"peers\"}`; the pattern and the refusal text are built from the map. In the comment above the map, add the caller's output paths to the sentence that lists what the allowed verbs read. Add the row `{\"read-only-lym\", \"loom_output_paths\", \"lym loom output-paths\", false}` after the `loom_peers` row in internal/shellguard/rows_integration_test.go. The verb is no stricter or looser than `lym loom peers`, already allowed: both reach hubgeom.ReconcileBeforeLoad in resolvePersistentPreRun (internal/loomcli/cli.go), which can reconcile hub config when the build stamp is stale, so do not describe the verb as writing nothing."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: handler
    location: internal/loomcli/outputpaths.go#outputPathsCmd
    summary: "Two refusals the new loom verb adds, a failed shuttle config load and a failed read of the run records, name no way forward, against PATTERN-refusal-way-forward."
    fix: "In internal/loomcli/outputpaths.go append a trailing clause to each message. Config load: `; way forward: fix the shuttle config the message names with lym config shuttle, then run lym loom output-paths again, or read the path in the prompt the session was started with`. Record read: `; way forward: run lym loom output-paths again, and if it still fails read the path in the prompt the session was started with`. Leave the two lymcwd errors bare, as the other loom verbs print them. Add no test: contracts/specs/refusal-spec.md exempts a propagated raw I/O failure, and the config branch is no critical case."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: contracts/stencils/shed/shed-template-driver.md:165
    summary: "After a resume the driver must write its stop report to the path the resume line names, but the verb and prompt_path still give the launch path, and the directive tells it to use the verb's."
    fix: "In contracts/stencils/shed/shed-template-driver.md, section `## Resume`, add after the sentence that starts `On it, stop your own watch job`: `That path replaces, for the stop report, the one lym loom output-paths prints, which stays the first attempt's: write to the path of the latest resume line.` Put the verb in backticks. Do not update the run record's OutputFiles on resume instead: stopOutcome, the session reading's OutputsExist and the run stop in internal/shuttleengine all judge a run finished by whether those files exist, so a fresh unwritten path would change them."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/shuttleengine/runoutputs.go#runOutputsOf
    summary: "prompt_path does not hold the start prompt after a relaunch: each relaunch rewrites prompt.md with a one-line continue or re-prompt text, so the directive's only source for an unlisted file's path is gone."
    fix: "Keep the start prompt in a file no relaunch writes. In internal/shuttleengine/run.go add a constant `startPromptFileName = \"start-prompt.md\"` beside promptFileName, and in `(*Runner).launch` write spec.Prompt to that file in runDir once prepareLaunch has succeeded, removing runDir and returning the error on a failed write as the neighbouring steps do. Only launch starts a run; relaunchForReprompt (relaunch.go) and relaunchUnderAccount (accountrelaunch.go) do not call it. In internal/shuttleengine/runoutputs.go have runOutputsOf return that file, in filepath.Dir(rs.PromptPath), as PromptPath when it exists, and rs.PromptPath otherwise, for a record an older binary started. Change the expected prompt_path in wiringOutputPaths (internal/loomcli/wiringfamily_backendhub_test.go) to start-prompt.md. Unverified: whether a test pins the exact file set of a run directory."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: contracts/stencils/webster/webster-prefix-fork.md
    summary: "An in-session webster implementer fork runs under Master's strand name, so the verb gives it outcome.yaml and summary.md, the two files it must never write, and the directive's fallback does not lead to its own report path."
    fix: "In contracts/stencils/webster/webster-prefix-fork.md, section `## Merriam's contract files are not yours`, add: `lym loom output-paths prints those two files to you as well, since you run in Master's session: never write to a path it prints. Right before you write your batch report, read its path again in this prompt file, the one your spawn instruction names.` Put the verb in backticks. Leave webster-body-implementer.md alone, since the cold recovery strand shares it and has a run record of its own that lists its report."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/runoutputs.go#ReadRunOutputs
    summary: "When the caller's own run record cannot be read, the verb logs it, falls back to the running agents of the newest step and reports success with another agent's files."
    fix: "In ReadRunOutputs keep the first loadRunState error with its run directory. After the loop, when strandName is not empty, own is nil and such an error was kept, return it wrapped as `read run record in <runDir>: <cause>` instead of falling back. Keep the fallback for an empty strandName and for a named strand when every record was read, since an orch standing in a run's worktree relies on it. Update the doc comment's sentences on the fallback and on undecodable records. The verb's record-read message, with the way forward F2 adds, then covers this case."
  - id: F7
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: contracts/orchrole/orch-role.md:364
    summary: "The orch's operator-ordered `.scratch/handoff.md` is a handoff the agent writes for itself, and its instruction neither keeps output paths out nor names the verb."
    fix: "In contracts/orchrole/orch-role.md extend the bullet on `.scratch/handoff.md` with a second sentence: `It holds no path of an output file: whoever writes the file gets it from lym loom output-paths, run in the run's worktree right before writing.` Put the verb in backticks."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/lymcwd/lymcwd_test.go:4
    summary: "The file header lists what the file covers and omits ResolveInside, which TestResolveWithin now asserts."
    fix: "In the header of internal/lymcwd/lymcwd_test.go add the line `// It covers ResolveInside, which accepts every directory of the checkout, over the same directories.` after the line on ResolveWithin's anchor-subtree acceptance."
---

The verb, the resolver and the directive make the change the board entry asks for.
What is missing sits where the directive reaches a role whose situation differs from a plain spawned agent:
the read-only answerer, a resumed driver, a relaunched session and an in-session webster fork.

I ran the three changed tests through the gate (`lym gate test` over `./internal/loomcli`, `./internal/lymcwd` and `./contracts/stencils`, tier 1).
They passed: 36 discovered, 36 passed, none skipped.
I did not run the verb from a built binary, because the installed lym predates it and a development build would reconcile this hub's config.

### [BLOCKING] The read-only answerer is told to run a verb its guard refuses

**Location:** `internal/shellguard/readonly.go#lymReadOnlyAllowed`
**Issue:** `contracts/stencils/autonomy/autonomy-answerer.md` renders the edit directive, which says to run `lym loom output-paths` right before writing an output file.
`AnswererSpec` (`internal/autonomyengine/answerer.go`) sets `ReadOnly: true`, and the read-only lym row lets `loom` through for `peers` alone.
PATTERN-refusal-way-forward says no stencil names a step agents' settings deny.
The directive's "When it refuses" sentence lets the answerer recover, so the cost in practice is one refused call; the severity comes from the constraint.
Both the affected-set and the scope lens raised this.

### [BLOCKING] Two refusals of the new verb name no way forward

**Location:** `internal/loomcli/outputpaths.go#outputPathsCmd`
**Issue:** The "no agent run is in progress" refusal carries a `way forward:` clause.
The messages for a failed `LoadConfig` and a failed `ReadRunOutputs` carry only the cause.
`pattern/PATTERN-refusal-way-forward.md` says every refusal reachable through a bound module's verbs names its way forward, and `contracts/specs/refusal-spec.md` classes an I/O failure as transient, whose message names the retry.
Some older loom verbs have the same gap, but the constraint binds the refusals this diff adds.

### [MEDIUM] A resumed driver is pointed back at its first stop report

**Location:** `contracts/stencils/shed/shed-template-driver.md:165`
**Issue:** `resumeReportPath` (`internal/loomcli/driverresume.go`) picks a fresh stop-report path and `driverResumeLine` types it into the pane.
The run record keeps the launch path from `driverSpec`, so the verb prints that one, and the start prompt holds it too.
The directive tells the driver to write to the path the verb prints and never to one it remembers.
A driver that obeys overwrites the first report, and nothing appears at the `stop_report` path `lym loom resume` returned.
All three lenses raised this.

### [MEDIUM] `prompt_path` loses the start prompt on a relaunch

**Location:** `internal/shuttleengine/runoutputs.go#runOutputsOf`
**Issue:** `prompt_path` is `<runDir>/prompt.md`, which each engine's `Prepare` overwrites with the launch's prompt.
`relaunchForReprompt` sets that to the gate's re-prompt text.
`relaunchSpec` sets it to a continue line after an account switch, a tenting change or a login renewal.
From then on the file names no path, while the directive says an unlisted file "has its path in the prompt file it names as `prompt_path`".
This hits the darn writer's stop markers, friction notes and lens reports, in the long sessions most likely to have lost the path from context.
The verb's help and the `RunOutputs.PromptPath` comment, which call it the prompt the agent started with, are wrong in the same case.
An interrupted run that is started again is not affected: its new prompt holds the task in full.

### [MEDIUM] A webster implementer fork gets Master's files from the verb

**Location:** `contracts/stencils/webster/webster-prefix-fork.md`
**Issue:** The fork inherits Master's directive and runs in Master's process, so the verb answers with Master's record: `outcome.yaml` and `summary.md` (`internal/websterengine/runlevel.go`).
The fork prefix says writing either one forges the run's judgment and halts the run.
The fork's own batch report is not listed, and its path is in a prompt file that the `begin-batch` envelope names and Master's prompt does not.
The directive therefore leads the fork away from its report and towards the two files it must not touch.
The prefix's existing ban limits the damage, which keeps this at MEDIUM.

### [LOW] An unreadable own record is answered with another agent's files

**Location:** `internal/shuttleengine/runoutputs.go#ReadRunOutputs`
**Issue:** A record that does not decode is logged and skipped.
When it is the caller's own, no record matches its strand name, and the fallback returns the other running agents of the newest step with exit 0.
Only the entry's `strand` field shows that the files belong to someone else.

### [LOW] The orch's ordered handoff has no output-path rule

**Location:** `contracts/orchrole/orch-role.md:364`
**Issue:** The board entry asks that the text an agent follows to write its own handoff keeps output paths out and names the verb.
The orch note template now does.
The role's bullet on `.scratch/handoff.md`, written when the operator orders a handoff, does not, and the orch renders no edit directive that would cover it.

### [NIT] The resolver test's header omits `ResolveInside`

**Location:** `internal/lymcwd/lymcwd_test.go:4`
**Issue:** The header lists each resolver the file covers, and the one this diff adds is missing.

## Focus questions settled

- **Coverage of roles:** the directive reaches every role in the opening-stencil map, and the stencils' own "write to this path" lines name the same path the verb prints. The exceptions are F1, F3 and F5.
- **Handoff and note stencils:** the three orch note requests all point at the note template, which carries the rule. F7 is the one gap.
- **Which run answers:** a finished run's directory is removed, or its record is older than the next run's, and reed numbers a name a live strand holds, so the newest record of a strand name is the caller's own. An agent no step started gets its own run. F6 is the remaining hole.
- **Are all files listed:** no, by design, and the fallback to `prompt_path` holds until a relaunch (F4).
- **Wiring:** the pre-run reconciles with the same resolver the verb uses, then skips arming. Help, audience and docs match the code apart from F2 and F4.
- **Tests:** the drift steps in the renamed file are unchanged, and the new cases test what their comments claim.

## Rejected

- The verb does not cover runs of different steps or ages in its test: no comment claims it does, the test-economy rule leaves a single branch untested unless it is critical, and `CreatedAt` has one-second resolution with no injected clock, so a test would have to rewrite a record by hand.
- Two records of one strand name within the same second tie on `CreatedAt`: a start retry waits five seconds, so no writer produces it.
- `wiringfamily_backendhub_test.go` breaks "no new test file": it is the renamed `wiringfamily_drift_test.go`, the old file is gone, and nothing names it any more.
- The stencils outside the darn writer do not name the verb beside each path: the rendered prompt carries the rule through the directive, which PATTERN-stencil-ownership makes its one statement.
- The verb writes hub config through the reconcile step, so it is no read: `lym loom peers`, which the read-only guard already allows, takes the same step.
