---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/burlerengine/prompt.go:580
    summary: "The closing line \"A ruling wins over an earlier call on the finding it bears on\" applies to every prior finding, but for a held finding not ruled in scope the round check refuses both moves the line invites, resolving it on a ruling and carrying it outside class decision."
    fix: "In priorFindingsBlock, scope the closing line to the findings marked ruled in scope, for example: \"A ruling wins over the parent's in-scope call on the finding it bears on. A finding held by the parent and not ruled in scope keeps the held rule whatever the rulings say: resolve it only by quoting an added entry's title, otherwise carry it as class decision.\" Extend the RulingRecordedSinceNarrowsTheInScopeCall row of TestComposePrompt_PriorRounds, or add a held-not-in-scope prior finding to its round, so the test pins that the held finding gets no narrowing mark. Leave roundCheck.priorEntry and carriedFinding (internal/burlerengine/roundcheck.go:224 and :275-280) unchanged."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/burler/burler-step-review.md:48
    summary: "The review step's rule for an in-scope prior finding says to resolve it only once the code does what it asks, while the new narrowedByRulingMark in the same prompt says to resolve it when the listed rulings leave nothing to build; the stencil was not updated, so the reviewer gets two contradicting rules."
    fix: "Extend the in-scope bullet of `### Rules for the prior findings` in contracts/stencils/burler/burler-step-review.md: when the block lists rulings, carry only what a ruling bearing on the finding leaves to build and quote that ruling in the carried finding's `fix`; resolve the finding when the rulings leave nothing to build, and quote the ruling in the entry's `answer`. Keep the held bullet as it stands, since F1 keeps held findings that are not in scope under it. Keep the wording consistent with narrowedByRulingMark (internal/burlerengine/prompt.go:445)."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/burlerengine/prompt.go:445
    summary: "The change description says the fix step's rule makes the fixer flag a ruling whose premise is false, but narrowedByRulingMark has the reviewer resolve an in-scope finding a ruling leaves nothing to build, so no fixer sees that ruling and its premise goes unchecked; that is the issue's own case, a ruling whose premise was false."
    fix: "Add to narrowedByRulingMark that the reviewer checks a ruling's premise against the code before narrowing or resolving on it. When the code shows the premise false, the reviewer carries the finding without narrowing it and quotes the ruling and the evidence in the carried finding's `fix`, so the fixer acts under the fix step's mistaken-ruling rule. Match the stencil bullet F2 changes. In _lym/landing/summary.md, rewrite the Design decisions bullet on the ruling's premise to describe the reviewer's check."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/loomcli/ruling.go:86
    summary: "A ruling recorded with `lym loom decision rule` while round N's review or fix is running reaches only round N+1's review. decisionRuleVerb writes and commits it but sends no live-run notice, and the fix step's parent ruling rule acts only on a parent message or a decision notice, so round N's fixer still builds what the ruling rejects."
    fix: "After a successful writeRulings in decisionRuleVerb, send the live-run notice that `decision add` sends, through notifyLiveRuns (internal/loomcli/decision.go:601, which takes the same decisionDeps), with one line that quotes the rendered ruling, and report the notified, held-back and failed strands in the envelope as the add verb does. Unverified: which halted state the rule verb should pass, since its deps read no halted state today. Add the notice to the change description's account of how the fix round gets a ruling."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/burlerengine/prompt.go:445
    summary: "The window is every ruling recorded since round N-1 started, with no ordering against the in-scope call, so a ruling recorded before the parent's later in-scope continue is marked as narrowing that call, and the closing line tells the reviewer it wins over an \"earlier\" call."
    fix: "Word narrowedByRulingMark and the closing line so they do not claim the ruling is the later call: a listed ruling bearing on an in-scope finding narrows it unless the parent's in-scope call came after it and asks for what the ruling rejected, in which case the reviewer carries the finding unnarrowed and names both calls in its `fix`. The round context carries no time for the circling decision (internal/shedadapters/circling.go writes none that BuildRoundContext reads), so this wording leaves the reviewer to judge from the rulings' dates."
  - id: F6
    severity: NIT
    class: design
    origin: handler
    location: internal/discussionparser/rulings.go:138
    summary: "RecordedRuling.ID is unused: rulingDigests and rulingsSincePreviousSnapshot, the only callers of RecordedRulings, read only Text."
    fix: "Drop the ID field from RecordedRuling, or make RecordedRulings return the block texts as []string, and update its doc comment, the package doc line in internal/discussionparser/doc.go:36 and both callers in internal/shedadapters/roundsnapshot.go and roundcontext.go."
---

### [MEDIUM] The ruling-wins line misleads the reviewer on held findings that are not in scope

**Location:** internal/burlerengine/prompt.go:580
**Issue:** `priorFindingsBlock` ends with "A ruling wins over an earlier call on the finding it bears on, an in-scope call by the parent included." The line covers every prior finding.
A routed decision finding that the parent ruled on with `lym loom decision rule --finding D3`, without `--in-scope`, appears in the next round with the held mark.
Given that line, the reviewer resolves D3 or carries it outside class decision.
The round check refuses both moves:
`roundCheck.priorEntry` refuses a resolved held finding whose answer quotes no added-entry title (`roundcheck.go:224`), and a ruling is no added entry.
`carriedFinding` refuses a class change on a finding that is not in scope (`roundcheck.go:278`).
The new text therefore leads to a refused review and a spent attempt.

### [MEDIUM] The review step stencil's in-scope rule contradicts the new narrowing mark

**Location:** contracts/stencils/burler/burler-step-review.md:48
**Issue:** The stencil tells the reviewer to resolve an in-scope finding "once the code does what it asks; otherwise mark it `open` and carry it".
`narrowedByRulingMark`, rendered into the same prompt, says to "resolve the finding when they leave nothing to build", which is a resolve without the code doing it.
The round check accepts either for an in-scope finding, but the reviewer reads two rules that disagree.
The diff changed the prompt block and left the stencil rule as it was.

### [MEDIUM] A ruling with a false premise is resolved at review and never checked

**Location:** internal/burlerengine/prompt.go:445
**Issue:** The Goal notes that "A ruling's premise was also not checked when it was recorded."
The change description declines this point because the fix step already makes the fixer flag a mistaken ruling.
On the path this diff adds, that reason does not hold.
A ruling that leaves nothing to build makes the reviewer resolve the in-scope finding, so the finding never reaches a fixer.
The fix step's premise rule (`burler-step-fix.md:106-107`) then never runs.
In the reported case, the false premise came to light only because the fixer met the ruling itself.

### [LOW] A ruling recorded mid-round does not reach that round's fixer

**Location:** internal/loomcli/ruling.go:86
**Issue:** The Goal asks that both review and fix rounds see the rulings in force.
The diff covers the case the issue reports, a ruling recorded between rounds, through the next review's carried `fix`.
A ruling recorded while a round's review or fix is running enters only the next round's window.
`decisionRuleVerb` sends no notice to live runs; only `add` and `replace` call `notifyLiveRuns`.
The fix step acts on a ruling only when it arrives as a parent message or a decision notice.
So that round's fixer builds what the ruling rejects.
The change description's line "The fixer reads only the review it fixes, so it gets the ruling through the carried finding's `fix`" does not cover this case.

### [LOW] The narrowing mark assumes the ruling came after the in-scope call

**Location:** internal/burlerengine/prompt.go:445
**Issue:** `rulingsSincePreviousSnapshot` lists every ruling recorded since round N-1 started.
That window includes a ruling recorded during round N-1's fix, before the parent's later `circling continue --in-scope`.
The mark and the closing line still present such a ruling as winning over an "earlier" call.
The reviewer may then drop work the parent's latest call asks for.

### [NIT] RecordedRuling carries an ID no caller reads

**Location:** internal/discussionparser/rulings.go:138
**Issue:** Both callers of `RecordedRulings` read only `Text`, so the `ID` field is unused surface.

## Focus verdicts

Each focus entry was driven to a verdict, so no focus departure is recorded.

- On whether a ruling reaches the agent that acts on the finding: the next review gets it, and the next fixer gets it through the carried `fix`; a ruling recorded mid-round does not reach that round's fixer (F4).
- On the window over several rounds, retries, resumes and snapshots with no digests:
  - `recordRoundStart` keeps an existing record, so a retry or resume never moves the start.
  - A snapshot with no `ruling_digests`, legacy or after a failed read, lists every ruling, which over-informs and is stated in the change description.
  - A finding carried after narrowing leaves class decision. The round after reads its quoted ruling in the carried `fix` and needs no relisting.
  - The ordering gap is F5.
- On the coherence of the mark and the closing line: F1 and F2.
- On other consumers: `burlercli/validate.go` builds the context through the same function, and the round check reads no `Rulings`. The review step stencil is the missed member (F2).
- On the Goal's coverage: the diff takes the Goal's first option. The premise point is F3.
- On docs and tests:
  - The package docs and the doc comments match the code.
  - `RulingRecordedAfterAnInScopeCallIsListed` drives the reported sequence through `BuildRoundContext`.
  - `RulingRecordedSinceNarrowsTheInScopeCall` drives the context into the prompt.
  - The two rows together cover the path at each package's public surface.
