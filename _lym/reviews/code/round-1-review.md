---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: handler
    location: "internal/dobbyengine/triage.go#triageLine"
    summary: At full the line goes to the triage agent, whose drafts still wait for the draft offer, so the Goal's own case of triaged drafts sitting unreleased at full is untouched on the main path
    fix: "Defer to the run's parent, who rules on one of two choices. (a) Accept the gap: the same-step release covers only tasks the orch makes, from a hand-on line, a failed agent start or a dobby with no agent seams, and the agent's drafts keep the draft offer; record that ruling. (b) Build what is missing: have the triage agent's settled tasks reach the orch with the same release ask and waits, for example by posting a line to the orch naming the tasks the agent made and each one's waits where orchReleases answers true for the agent's listing, and change contracts/stencils/beam/beam-template-triage-agent.md step 5 and the role-triage.md sentence on the agent's drafts to match. Unverified: whether the incident on 2026-12-13 came from agent-made drafts; the dobby log of that day would show it."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: "internal/dobbyengine/triage.go#orchReleases"
    summary: orchReleases reads the release-draft row at the note's own chain, but a bundle of fixes moves into the project board.bundled_fixes_project names, whose run_settings can set a lower beam.autonomy that the draft offer would honour
    fix: "In internal/beamcli/dobbytriage.go triageNotes, also resolve the autonomy level of the project the loaded board config's BundledFixesProject names (hubgeom.TaskSettingChainFromBoard on that slug, then dobbyengine.LookupAutonomy), once per read, and carry it on dobbyengine.TriageDeps or each NoteView (for example a BundledFixesLevel field, with a read flag). In orchReleases, also require stopclass.Decide(stopclass.ActionReleaseDraft, ...) to answer VerdictOrch at that reading whenever the line could bundle fixes, so a line never asks to release a task the offer would leave to the operator. Add the case as a row of AReleaseDraftCellAtOperatorKeepsTheDraftOffer. Unverified: that TaskSettingChainFromBoard accepts a project slug without a worktree; read hubgeom/tasksetting.go worktreeAnchor first."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: contracts/orchrole/role-triage.md:54
    summary: The same-step release ignores the offer's project rule, which releases a task in an ordinary project only through that project, never while the project carries a status, and only once every draft member qualifies
    fix: "In contracts/orchrole/role-triage.md (the bullet at line 54) and contracts/stencils/autonomy/autonomy-kind-triage.md (line 10), add: a task that stays in a project other than a done project, a beam or the project board.bundled_fixes_project names is left a draft, with no depends_on set here, since the draft offer releases it with its project. Keep the release-draft row text in internal/stopclass/actions.go and docs/overview.md as is."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: contracts/orchrole/role-triage.md:56
    summary: The line's waits are read when the line is written, so a task the orch releases from another line, sweep line or draft offer before it settles this one is missing, and the text does not tell the orch to add it, as the draft-offer stencil does
    fix: "In contracts/orchrole/role-triage.md (the set-deps sentence at line 56) and contracts/stencils/autonomy/autonomy-kind-triage.md (line 11), extend the depends_on list with: each still open task you released since the line was sent, from another line or a draft offer, that shares a module label with the task. Mirror the draft-offer stencil's wording in contracts/stencils/autonomy/autonomy-kind-draft-offer.md, which already asks for this."
  - id: F5
    severity: MEDIUM
    class: design
    origin: handler
    location: contracts/orchrole/role-triage.md:56
    summary: "A wait worded as the task made from an older note has no rule for an older note that becomes no task (skipped, left a note, triage_skip set) or that is folded into another note's bundle"
    fix: "In contracts/orchrole/role-triage.md (line 56) and contracts/stencils/autonomy/autonomy-kind-triage.md (line 11), add after the set-deps sentence: a wait on the task made from a note that became no task is dropped, and one on a note folded into a bundle names the bundle's task. Optionally add the same sentence to the releaseWaits doc comment in internal/dobbyengine/triage.go."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/dobbytriage.go:90
    summary: ModuleWaits keeps a task that already waits on the note's slug, directly or through other entries, which planOffers drops because the board refuses the cycle, so the orch's set-deps is refused
    fix: "In triageNotes (internal/beamcli/dobbytriage.go), skip an other task from which the note's slug is reachable over depends_on and project membership, as planOffers' reaches check does in internal/autonomyengine/release.go. Build the edges once per read before the notes loop."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/dobbytriage.go:34
    summary: A board config load failure now fails every triage tick and every hand-on, proposal levels included, and the error carries no context naming the board config
    fix: "In hubTriageDeps' Notes closure (internal/beamcli/dobbytriage.go:34), wrap the LoadConfig error as fmt.Errorf(\"load the board config for the notes' module labels: %w\", err), so the tick's \"read the board's notes\" log names the cause."
  - id: F8
    severity: LOW
    class: design
    origin: handler
    location: internal/dobbyengine/intake_test.go:688
    summary: The rule that one note whose release-draft cell reads operator keeps the whole line on the draft offer guards the operator's override, yet the subtest lists that note alone, so a regression to any-note-releases would still pass
    fix: "In the AReleaseDraftCellAtOperatorKeepsTheDraftOffer subtest (internal/dobbyengine/intake_test.go:688), add a second note at full with no override, sharing the module label, to h.notes, and keep the assertions: one line, the draft-offer wording and no waits on. Unverified that the extended subtest fails once orchReleases is broken to answer true when any note reads orch; check by hand."
---

### [MEDIUM] The main path at full, the triage agent, still waits for the draft offer

**Location:** `internal/dobbyengine/triage.go#triageLine`

**Issue:** At `full` the `darn-from-triage` row gives the line to lym, and `postTriage` starts a triage agent in place of posting it (`triageAgentTakes`, `triageagent.go:201`).
The agent makes drafts and releases nothing (`beam-template-triage-agent.md` step 5), and its drafts reach the orch only as draft offers.
The new release ask therefore reaches the orch only on a hand-on line, a failed agent start or a dobby without agent seams.
The Goal's Seen section is about triaged drafts at `full` waiting for the offer, and its Idea keeps the offer for "drafts made outside triage".
The change description states the agent's path as a design choice, but the record holds no ruling on it, so the parent decides.

### [MEDIUM] orchReleases reads the note's chain, not the bundled-fixes project's

**Location:** `internal/dobbyengine/triage.go#orchReleases`

**Issue:** `hubgeom.TaskSettingChainFromBoard` walks from an entry up its `Project` chain and picks up each entry's `run_settings` (`internal/hubgeom/tasksetting.go:58-80`).
A bundle goes into the project `board.bundled_fixes_project` names (`role-triage.md:52-53`), and the offer reads the level of the task it made (`release.go`, `offered`).
When that project sets a lower `beam.autonomy`, the offer leaves the release to the operator, but the line has already asked the orch to release it.

### [MEDIUM] The same-step release bypasses the offer's project rule

**Location:** `contracts/orchrole/role-triage.md:54`

**Issue:** `planOffers` offers a task in an ordinary project only as its project's unit.
That happens only once the project carries no status and stands under no park, and every draft member qualifies; it is then released in one `SetStatusReleasingProject` write.
A project holding a status keeps its members unoffered.
A note's task stays in the note's project (`role-triage.md` "It stays in the project of its note"), and the new text releases it alone with `set-status`.
That bypasses the project's hold and the all-members rule.

### [MEDIUM] Waits go stale between the line and the orch's settling

**Location:** `contracts/orchrole/role-triage.md:56`

**Issue:** `ModuleWaits` is computed when `triageNotes` reads the board for the line.
Say a line at one tick lists note A and a later line lists note B on the same module, and the orch settles them in order.
B's line was written while A was still a note, so it names no wait on A's released task.
The orch is told to set `depends_on` to "every wait its notes' items name", so both tasks run at once on one module.
The draft-offer stencil already covers this with "add each still open draft you released, from this offer or another".

### [MEDIUM] "the task made from <note>" is undefined when that note yields no task

**Location:** `contracts/orchrole/role-triage.md:56`

**Issue:** `releaseWaits` names a wait on the task made from each older note of the line that shares a module label.
An older note may be skipped (outsider text, parked, `triage_skip`), left a note (feature, wide, Discussion), or folded into another note's bundle.
Neither stencil says what the wait becomes in those cases, and a `set-deps` naming the note slug would hold the task on an entry that never runs.

### [LOW] ModuleWaits can name a task that closes a cycle

**Location:** `internal/beamcli/dobbytriage.go:90`

**Issue:** `planOffers` leaves out a task from which the draft is reachable (`reaches`), since the board refuses a cycle.
A promoted note keeps its slug, so a task whose `depends_on` names the note gets listed as a wait, and the orch's `set-deps` is refused.

### [LOW] Board config load failure fails the whole triage tick without context

**Location:** `internal/beamcli/dobbytriage.go:34`

**Issue:** The new `LoadConfig` in `Notes` returns its error bare.
`triageStep` logs it as "read the board's notes" (`triage.go:287-290`), and `triageHandOnLine` fails the same way, so nothing names the board config as the cause.

### [LOW] The mixed-reading line is not tested

**Location:** `internal/dobbyengine/intake_test.go:688`

**Issue:** The change description's design decision is that one overridden note keeps a mixed line on the draft offer, so bundling never bypasses an override.
The subtest lists the overridden note alone, so it cannot tell `orchReleases`' every-note rule from an any-note rule.

## Rejected

- Using the `releaseAsk` constant as the expected substring in tests is not tautological: the assertion tells the release branch from the draft branch, and the exact wait wording is pinned by literals.
- A missing test for the `ModuleWaits` status filter (draft, done) is a single-case gap whose break releases nothing wrongly by itself, so it is no finding under the test-economy rule.
- The sweep-line release has no test of its own; `sweepLine` shares `orchReleases` and `triageItems` with `triageLine`, which is pinned, so no finding.
- The release-draft row text and its rendered copy in `docs/overview.md` agree, and `board-policy.md`, `orch-role.md` and `autonomyengine/doc.go` still hold, so no stale text was found.
- The scope lens found every change traced; F1 is raised separately because the Goal's "outside triage" wording leaves the agent's drafts open, which is the parent's call, not a scope trace failure.
