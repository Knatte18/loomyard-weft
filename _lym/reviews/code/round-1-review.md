---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: contracts/stencils/loom/loom-fragment-run-limits.md:16
    summary: The run-limits fragment says an own-entry step is left out only once the parent records its drop. That timing contradicts the darn writer's leave-it-out-from-the-start route and the Code-Review rubric's unrecorded-parent-correction route.
    fix: "In loom-fragment-run-limits.md, under **The task's own board entry.**, replace the two lines that open `A step the board entry or the decision record asks for that would make such a change is left out only once the run's parent records its drop` with: `A step the board entry or the decision record asks for that would make such a change is never made. The run's parent records its drop as an Added after Discussion entry with lym loom decision add; once a Code-Review round has run, the record takes no such entry, and the parent rules on the drop with lym loom decision rule.` Leave the timing to each reader's own lines: loom-template-plan.md keeps `plan without the step only once the record carries that entry`, and darn-template-write.md keeps `leave it out from the start`."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/loom-plan-spec.md:435
    summary: The plan spec's skeleton still says `<the canonical section above, verbatim>`, but no section stands above any more. Its new pointers name `loom-fragment-rename-mechanic` and `loom-block-plan-format` by name alone. A reader that reads the spec without the plan writer's prompt, such as the plan fixer at webster-template-plan-fix.md:26, cannot reach either text.
    fix: "In contracts/specs/loom-plan-spec.md, replace `<the canonical section above, verbatim>` at line 435 with `<the section the stencil loom-fragment-rename-mechanic holds, verbatim>`. At line 240, after the stencil's name, add its deployed place: `loom/loom-fragment-rename-mechanic.md` under the hub's stencils directory, the Bolt checkout's `_lym/stencils/`. At lines 25-26, give `loom-block-plan-format` the same way, as `loom/loom-block-plan-format.md` under that directory. The directory comes from the stencils' own header comments and stencilstore.RelPath; I did not check a live hub's copy."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: contracts/specs/loom-final-summary-spec.md:18
    summary: The spec's validation list now mixes the parse checks every consumer applies with the title cap, empty body and Co-Authored-By checks that only ValidateDescription makes. Read with line 127's statement that a malformed artifact is a hard error at Finalize, it claims Finalize refuses a long title, which it does not.
    fix: "In loom-final-summary-spec.md's `## Format and validation`, keep the first four bullets as the parse checks every reader applies. Move the title cap (72 characters), the non-empty body and the Co-Authored-By rule into a sentence after the list: `lym loom validate-description` and every gate that checks a change description refuse them too, and `Publish` and `Finalize` do not check them. That matches the `## Merge danger` section's wording and internal/summaryparser/description.go:83-96, whose callers are loomcli validate, landingshed describe and beamdescribe, and beamcli deps."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/shellguard/readonly.go:35
    summary: The diff adds `description-rules` to the read-only lym row, but nothing in the task asks for that. The only read-only session, the autonomy answerer (internal/autonomyengine/answerer.go:142), is not one of the readers the diff points at the verb.
    fix: "Remove `description-rules` from lymReadOnlyAllowed[\"loom\"] in internal/shellguard/readonly.go, and restore the comment line above it to `The loom verbs also read the caller's output paths.`. If a read-only reader does need the verb, keep the entry, and in the change description's design decisions name that reader and the text that tells it to run the verb."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/planparser/join.go:37
    summary: The new fragment's header says its fenced section is the text internal/planparser writes into a joined plan, word for word. No test holds canonicalRenameMechanic equal to that section, so the two can drift silently.
    fix: "Add a tier-0 test in package planparser, beside join.go's tests. It cuts the fenced markdown block's body out of stencils.LoomFragmentRenameMechanic (contracts/stencils), drops the `## Rename mechanic` heading line and the blank line after it, and asserts the rest equals canonicalRenameMechanic. Unverified: that planparser's tests can import contracts/stencils without an import cycle. If they cannot, drop `, word for word` from the fragment's header comment and from LoomFragmentRenameMechanic's doc comment instead."
  - id: F6
    severity: NIT
    class: design
    origin: handler
    location: internal/loomcli/descriptionrules.go#descriptionRulesHub
    summary: descriptionRulesHub copies beamcli's hubOfCwd body and error text line for line, so two specverb callers now hold the same cwd-to-hub resolver.
    fix: "Add an exported `HubOfCwd(ctx context.Context) (string, error)` to internal/specverb/specverb.go, with the body and way-forward error of internal/beamcli/cli.go#hubOfCwd. Pass specverb.HubOfCwd at both call sites, and delete descriptionRulesHub and hubOfCwd. Unverified: whether PATTERN-cwd-resolution lets specverb import lymcwd. If it does not, leave the copies in place."
  - id: F7
    severity: NIT
    class: consistency
    origin: handler
    location: contracts/stencils/stencils.go#LoomFragmentCardClaims
    summary: Three of the new fragments' doc comments list each current includer by name. That is a perishable consumer list; the sibling fragments' comments name the group instead.
    fix: "In contracts/stencils/stencils.go, reword the includer line of three doc comments to name the group. LoomFragmentCardClaims: `Each text that writes or reviews plan cards includes it by name.` LoomFragmentRenameMechanic: `Each plan-writing prompt includes it by name.` LoomFragmentDesignWriteLimits: `Each design agent's prompt includes it by name.`"
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1791
    summary: "`description-rules` joins the loom verb list at docs/overview.md:1521, but the per-verb prose that describes `output-paths` around line 1791 says nothing of the new verb."
    fix: "Beside the `output-paths` paragraph near docs/overview.md:1791, add one sentence: `lym loom description-rules` prints the hub's copy of the final-summary spec, the format and content rules of a change description, from any worktree of the hub, and arms no run."
---

### [MEDIUM] Run-limits fragment imposes the plan writer's timing on every reader

**Location:** contracts/stencils/loom/loom-fragment-run-limits.md:16

**Issue:** The fragment says an own-entry step "is left out only once the run's parent records its drop".
The darn writer, which includes the fragment, is still told to "leave it out from the start and ask your parent to record the drop" (darn-template-write.md:103).
The Code-Review rubric, which includes it too, treats a step left out before the record carries the entry as an unrecorded parent correction (loom-rubric-code-review.md:154-160), so leaving it out early is a legitimate route.
The old copies held the wait-for-the-record timing only in the plan writer.
The merge has made it the rule for every reader, the sampler included, and the sampler records operator calls itself.

### [MEDIUM] Plan spec pointers that readers cannot follow

**Location:** contracts/specs/loom-plan-spec.md:435

**Issue:** The diff removed the verbatim `## Rename mechanic` block from the spec.
The worked skeleton still holds `<the canonical section above, verbatim>`, which now points at nothing.
The new pointers name the fragment and the format block "which the plan writer's prompt carries", by name alone.
The plan fixer reads this spec for the card format and carries neither, so it can reach neither the verbatim section nor what a card is.

### [LOW] Final-summary spec's validation list overstates what Publish and Finalize check

**Location:** contracts/specs/loom-final-summary-spec.md:18

**Issue:** The list says each item "is checked", and line 127 says a malformed artifact is a hard error at Finalize.
The 72-character cap, the empty-body check and the Co-Authored-By check live only in `summaryparser.ValidateDescription`, which Publish and Finalize never call; the parse in `summary.go` checks only the first four items.
The `## Merge danger` section states its own scope correctly; this list does not.

### [LOW] Read-only allowlist entry no reader needs

**Location:** internal/shellguard/readonly.go:35

**Issue:** The read-only switch is turned on only for the autonomy answerer.
None of the texts the diff points at the verb runs read-only: the Describe session, its reviewer, the beam describer and the orch.
The entry widens what a read-only session may run, and nothing in the task asks for it.

### [LOW] Rename mechanic's Go copy is not held to the fragment

**Location:** internal/planparser/join.go:37

**Issue:** A joined plan gets `canonicalRenameMechanic`, and a single writer copies the fragment's fenced section.
The fragment's header says the two are word for word the same, but no test checks it.
The gap existed before the diff, but the diff adds a new written claim on top of it.

### [NIT] Duplicated cwd-to-hub resolver

**Location:** internal/loomcli/descriptionrules.go#descriptionRulesHub

**Issue:** The function's body and its error text are the same as `beamcli.hubOfCwd`, and both serve `specverb.Command`.

### [NIT] Enumerated includers in fragment doc comments

**Location:** contracts/stencils/stencils.go#LoomFragmentCardClaims

**Issue:** The doc comments of `LoomFragmentCardClaims`, `LoomFragmentRenameMechanic` and `LoomFragmentDesignWriteLimits` list each includer by name.
A new includer then forces an edit to these comments, which scribe's code-quality rule on consumer lists forbids.

### [NIT] Overview prose omits the new verb

**Location:** docs/overview.md:1791

**Issue:** The verb appears in the list of loom verbs, but the overview's per-verb prose does not describe it, as it does `output-paths`.

## Rejected

- The Discussion-Write and Plan-Write writers read their rubric raw through twill's `rubric_path`, so they see bare `{{template ...}}` lines. Not a defect: each writer carries `loom-fragment-run-limits` and `loom-fragment-card-claims` in its own prompt under the same headings, and its lens forks inherit that context. The change description names this under things to check by hand.
- The final-summary spec repeats the list of tooling names that `loom-fragment-tooling-names` holds. Not a defect: job 5 of the study puts the names to avoid in the spec, and keeps the fragment as the rule for repository files.
- The copies left in the board skill (`SKILL.md:151-156`), `role-run-calls`, `autonomy-kind-run-post` and `loom-rubric-code-review-brief:49`. These are out of scope: the study leaves them to later tasks, or keeps them apart as summaries.
- Correctness of the new verb, the pre-run skip, the `ReadForEngine` switch in mergeresolve, the shellguard pattern and the test edits. The code-correctness lens ran each one and found it correct. The `repeatedLineList` changes only lower or remove entries.
