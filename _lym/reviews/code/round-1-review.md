---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: handler
    location: contracts/stencils/burler/burler-fix-self-check.md:26
    summary: "Step 4 of the fix self-check still restates two rules that fan-fragment-dispositions now owns (weigh each finding twice, and the severity sentence), so the Burler fixer reads them twice, against PATTERN-one-job-text."
    fix: "In contracts/stencils/burler/burler-fix-self-check.md step 4, replace the first line with `4. Judge every fork finding: merge duplicates across lenses, then give each one of the three dispositions of the Fix-everything rule above, decided in that order.` and delete the next line, `Severity decides how a finding is reported, not whether it is weighed.` Keep the line about the write surface and git discipline. If the repeated-line scan then reports a lower count for a set that holds burler-fix-self-check, lower that entry in contracts/stencils/jobtexts_list_test.go to the count the scan reports."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: contracts/stencils/twill/twill-judge-critical.md:13
    summary: "The dispositions section now sits after step 5, so the directive's closing step `6.` lands right after disposition `3. Fix as proposed` and its two trailing lines. A writer reads step 6 as part of the dispositions list, and the dispute-evidence lines read as part of disposition 3."
    fix: "In contracts/stencils/twill/twill-judge-critical.md, move the block that runs from `The dispositions of step 4:` through `Keeping a waiver, a deferral or an unplanned test against a finding is a dispute and needs the same evidence.` above step 4, with a blank line before step 4. Change step 4's `by the rules below` to `by the rules above`. The rendered directive then reads step 3, the dispositions, then steps 4, 5 and 6 in order. Update the file's leading comment if it says where the include sits."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: contracts/stencils/burler/burler-assist-cluster-fan.md:23
    summary: "The assistant's fanned cluster rules still hold their own copy of the steps fan-fragment-run owns: write nothing while any member is outstanding, and save each report verbatim, a missing report included. Job 12 lists this stencil as a copy and proposes a marker for the member word, and the board entry asks every stencil that states the rule to include the shared text."
    fix: "Move the wait sentence, `Wait for every fork to return: {{template \"engine-fork-wait\"}}`, out of contracts/stencils/fan/fan-fragment-run.md into each fork includer (twill-directive, burler-fix-self-check, burler-cluster-fan), right before their include. Replace `fork` in the fragment's two remaining sentences with a marker such as `{{.fan_member}}`. Fill that marker with `fork` from internal/twilldirective and from burlerengine's clusterRulesBlock and selfCheckBlock, and with `subagent` for the assistant's block. Then replace lines 23 to 26 of burler-assist-cluster-fan.md, the write-nothing and save sentences, with `{{template \"fan-fragment-run\"}}`, and update markers_test.go and each file's leading comment. Unverified: that each of those Go renderers' value maps can take one more key with no other change. I read only their ReadForEngine calls."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: contracts/stencils/weaver/weaver-template-batch.md:159
    summary: "Row 6 of the study's first table stays unsettled. Weaver still reports FAILED over a batch-gate failure its cards did not cause, and Webster reports OK. The study recommends the opposite (decision 2), and no decision or ruling in the record authorises the writer's call."
    fix: "Defer to the run's parent, who rules on one of two choices. (a) Accept Weaver staying stricter, as the status bullet now says, and record that as a ruling. (b) Have Weaver report OK over failures its cards did not cause, listed as Webster lists them. This needs a change to the Go that records a Weaver batch (internal/weaverengine), which the writer says records OK only when every gate passed. Leave the stencil as it stands until the parent rules."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/weaver/weaver-template-batch.md:106
    summary: "The Weaver batch keeps an inline copy of the working-directory rule that loom-fragment-worktree-root now states for a session that changes code in a task's worktree. The Webster implementer includes that fragment."
    fix: "Replace the line at contracts/stencils/weaver/weaver-template-batch.md:106 and the `{{template \"engine-absolute-paths\"}}` line after it with `{{template \"loom-fragment-worktree-root\"}}`. Keep Weaver's own `Follow the gate rule ... for every gate call` and background lines. Pass a `worktree_root` value from internal/weaverengine/render.go's value map, and name the marker in the template's leading comment. Unverified: which field of the batch's render input holds the worktree root; I did not read that input struct. If none does, narrow the fragment's leading comment to the gate fixers and the Webster implementer instead."
  - id: F6
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: contracts/stencils/twill/twill-writer-fork.md:27
    summary: "Job 12's shared text is one twill-writer-fork stencil with a marker for the validator's steps. The diff keeps two stencils that still share 8 lines and puts only the resume rules in a fragment, a departure that only the change description explains."
    fix: "Defer to the run's parent, who either accepts the two-stencil split with its reason (the validator's text differs in five places), recorded as a ruling, or asks for the single stencil the study proposes. Leave the stencils as they stand until the parent rules."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: contracts/stencils/gatefix/gatefix-fragment-commit-rules.md:8
    summary: "The Webster verify fixer lost the pointer to the Pattern-Departure trailer's shape (`loom-plan-spec.md`'s `## Pattern-Departure trailer` section), which its body stated before the merge. The shared commit rules name no shape."
    fix: "In contracts/stencils/gatefix/gatefix-fragment-commit-rules.md, end the Pattern-Departure bullet with `, in the shape the \"## Pattern-Departure trailer\" section of loom-plan-spec.md defines`. Use backticks around the section name and the file name, as the old Webster line did."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/darnengine/spec.go:257
    summary: "makeChangeList fills the three joined parts as one template, but a fill error names only the head stencil, so an error in darn-fragment-measurements or darn-fragment-docs-and-commits points at the wrong file."
    fix: "In makeChangeList, change the error to name all three parts, for example `fmt.Errorf(\"fill stencils %s, %s and %s: %w\", head, measurementsStencil, docsAndCommitsStencil, err)`."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:68
    summary: "The blast radius says `stencils`, but the diff also changes the shell guard's gate rule, which every session's system prompt carries, and the darn writer's prompt assembly in internal/darnengine."
    fix: "In _lym/landing/summary.md's `## Merge danger`, change the line to `**Blast radius:** prompts`."
  - id: F10
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/webster/webster-body-implementer.md:78
    summary: "The line giving the Pattern-Departure trailer's shape comes before the implementer-fragment-card include, whose PATTERN departures bullet states the rule the shape qualifies."
    fix: "Move the line `A PATTERN departure's trailer takes the shape ...` from before `{{template \"implementer-fragment-card\"}}` to just after it, with a blank line between them."
---

### [BLOCKING] The fix self-check restates the dispositions rule

**Location:** contracts/stencils/burler/burler-fix-self-check.md:26

**Issue:** Job 12 merged the dispositions into `fan-fragment-dispositions`, and `burler-step-fix` now includes it. That fragment opens with `Weigh each finding twice: its premise, and the change it proposes.` and `...decided in this order; severity decides how a finding is reported, not whether it is weighed.`
Step 4 of the self-check, in the same Burler fixer prompt, still says to `weigh each finding twice, its premise and the change it proposes` and `Severity decides how a finding is reported, not whether it is weighed.`
`PATTERN-one-job-text` says every text that needs a job's rules includes the owner and "restates none of them", and that "A text may say what its own reader does about a rule, never the rule again."
The board entry also asks every stencil that states one of these rules to include the shared text instead.
The pointer to "the three dispositions of the Fix-everything rule above" is enough on its own.
The affected-set lens filed this at LOW. It is raised to BLOCKING here because the step-1 constraints make every breach of a listed PATTERN entry BLOCKING.

### [MEDIUM] The twill critical judge's dispositions push the closing step into their list

**Location:** contracts/stencils/twill/twill-judge-critical.md:13

**Issue:** `twill-directive` renders `{{.judge_steps}}` and then `{{.closing_step}}`, and `twilldirective.go:29,121` fills the closing step as a line that opens `6.`.
With the dispositions now after step 5, the rendered prompt reads: `5. Record ...`, then `The dispositions of step 4:`, then dispositions `1.` to `3.`, then two unindented lines, then `6. Run ... again until it passes, then end your turn.`
`A dispute's evidence is ...` and `Keeping a waiver ...` follow disposition 3 with no blank line, so they read as part of `Fix as proposed`.
`6.` then reads as a fourth disposition, not the directive's last step.
The change description names this under "To check by hand", and it does not read in order.

### [MEDIUM] The assistant's fanned review keeps its own copy of fan-fragment-run

**Location:** contracts/stencils/burler/burler-assist-cluster-fan.md:23

**Issue:** Job 12 names `burler-assist-cluster-fan` among the copies of the spawn, wait and save steps.
Its proposal reads: "The word for a fork is a marker too, since the assistant's fan runs fresh subagents."
The diff leaves the stencil's own `Write nothing to your report while any subagent is outstanding ...` and `... save each subagent's final message verbatim ... a subagent that returned no report gets its file too.` inline.
Those are the same rules `fan-fragment-run` holds with "fork".
Only its wait differs, which comes from `engine-assist-fan`.
The writer's reason, that an assistant runs subagents and not forks, is the case the study's marker answers.
The phrase row misses this copy only because the word "subagent" stands where "fork" does.

### [MEDIUM] Row 6 is settled against the study's recommendation with no recorded decision

**Location:** contracts/stencils/weaver/weaver-template-batch.md:159

**Issue:** The board entry asks for rows 4 to 6 of the first table.
Row 6 is the disagreement over whether an implementer reports `OK` over a batch-gate failure its cards did not cause, and decision 2 of the study recommends yes for Weaver.
The diff keeps both rules apart.
Webster's status paragraph still allows `OK` with `unrelated` failures listed, and Weaver's status bullet now says why it does not.
The decision record's `## Decisions` and `## Rulings` are empty, so the call rests only on the change description's design decision.
That is the writer's claim, not a recorded call.
The choice is the parent's to make.

### [LOW] The Weaver batch keeps an inline working-directory rule

**Location:** contracts/stencils/weaver/weaver-template-batch.md:106

**Issue:** `Your session's working directory already is the worktree root: run every Bash command from there and give paths in Bash commands worktree-relative.` stands inline.
The diff made `loom-fragment-worktree-root` the one text of that rule.
That fragment's comment calls itself where "a session that changes code in a task's worktree runs its shell commands", and the Webster implementer includes it.
This finding is LOW rather than a PATTERN breach because the study's job list does not name the working-directory rule for the Weaver batch; the writer drew the fragment's scope.

### [LOW] The twill writer-fork pair stays two stencils

**Location:** contracts/stencils/twill/twill-writer-fork.md:27

**Issue:** Job 12's shared text is "One `twill-writer-fork`, with a marker for the validator's steps, replaces the pair."
The diff shares the resume rules through `twill-fragment-writer-fork-resume` and keeps both stencils.
`jobtexts_list_test.go` still lists 8 shared lines for the pair.
The change description gives a reason, that the validator's text differs in five places and would move into Go strings, but no decision records it.

### [LOW] The Webster verify fixer loses the trailer-shape pointer

**Location:** contracts/stencils/gatefix/gatefix-fragment-commit-rules.md:8

**Issue:** Before the merge, `webster-body-verify-fix` said the trailer goes "in the shape `loom-plan-spec.md`'s `## Pattern-Departure trailer` section defines".
The shared commit rule now says only "records the departure as a `Pattern-Departure:` trailer in that `fix:` commit".
This drops a rule the answer key did not ask to change.

### [LOW] makeChangeList names the wrong stencil in a fill error

**Location:** internal/darnengine/spec.go:257

**Issue:** The three parts are joined and filled as one template, under `missingkey=error`.
A parse or marker error in either appended part comes back as `fill stencil darn-fragment-make-change...`, which sends an operator to the wrong file.

### [LOW] The blast radius names less than the diff can break

**Location:** _lym/landing/summary.md:68

**Issue:** `**Blast radius:** stencils` leaves out `internal/shellguard/rows.go`'s gate rule.
That rule rides every session's system prompt and the refuse-raw steer, and it re-renders the settings golden.
It also leaves out `internal/darnengine`'s three-part Step 4 assembly.
The door call `two-way` holds, since no record format, config meaning or outward push changes.

### [NIT] The trailer shape is given before the rule it qualifies

**Location:** contracts/stencils/webster/webster-body-implementer.md:78

**Issue:** `A PATTERN departure's trailer takes the shape ...` comes before `{{template "implementer-fragment-card"}}`, and that fragment's last bullet is what says to record the trailer.

## Notes on the focus directive

- **Fragments against the study's text:** the study gives a shared text word for word only for job 7, "the three sentences".
  `loom-fragment-external-tools` holds two of them word for word, and the third, the detached-process ban, moved to both edit-directive copies, as job 7 proposes.
  For jobs 8 to 13 the study names the content, not wording, and every job has its shared text, with the gaps in F3, F4 and F6.
  Jobs 7, 8, 9, 10, 11 and 13 are covered as the study proposes.
  The gate fixers' text is three fragments where the study proposed two, which still covers what it asks.
- **Copies left inline:** F1, F3 and F5.
  No other copy of the merged rules turned up in a grep of `contracts`, `plugins` and `internal`.
  The arbiter's and the conflict resolver's ban copies are gone, and both templates render `edit_directive`.
  The Bouncer's wait includes `engine-await-ready`, with the hour's timeout `engine-foreground-timeout` gives the other waits.
- **Registrations and tests:** every new stencil is registered in `stencils.go` and has a `markers_test.go` row.
  The marker lists that shrink lose only markers that moved into an included fragment.
  Every `repeatedLineList` entry is lowered or removed, none raised or added, so no check is loosened.
  The include depth, body to fix rules to worktree root to engine blocks, fits `fragmentLevels = 2`.
- **Rendered output:** F2 is the one ordering defect.
  In the ungated darn list, the external-tools fragment's second line renders unindented inside item 3.
  As raw text it still reads as part of that item, so it is not raised.
  The settings-golden churn is 32 identical insertions of `gateRuleAnswers` and nothing else.
- **Changes outside `contracts/stencils`:** `internal/darnengine/spec.go` builds job 10, and `internal/shellguard` builds job 11.
  The `docs/research` preamble and README edits follow `PATTERN-research-preamble`.
  All of these are in scope.
