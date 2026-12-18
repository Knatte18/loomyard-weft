---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: contracts/stencils/jobtexts_test.go:208
    summary: Jobs 16 and 17 each now stand in one text, role-review-request.md and role-findings.md, but the phrase table gains no row for either, which PATTERN-one-job-text requires of the change that merges a job's copies.
    fix: "In `jobPhraseRows` in contracts/stencils/jobtexts_test.go, after the three run-calls rows, add two rows. (1) job \"answering a request to review a run's step\", owned by the orch file role-review-request.md, with lower-case phrases only its rule uses, such as \"for a call it wants made rather than fixed\". (2) job \"where the orch files a bug in lym\", owned by role-findings.md, with a phrase such as \"lym's own bugs included when this hub works on loomyard\". Key each `owns` with `ownedBy` on the key `registeredBodies` gives that orch file. The `orch-role-<name>` form `repeatedLineList` uses suggests `orch-role-review-request` and `orch-role-findings`, but that is unverified: I did not read `registeredBodies`. Check that each phrase appears in no other scanned text before you pick it."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: contracts/stencils/autonomy/autonomy-kind-run-post.md:2
    summary: "The run-post instruction lost its line \"Never ask the operator for a whole run of the tmux tier on a hub under the `go` scoper\". The spec it now points to says \"The run's parent asks the operator for that run\", so the change reverses a level-bound autonomy rule the board entry says to build over, and the change description does not name the reversal."
    fix: "In contracts/stencils/autonomy/autonomy-kind-run-post.md, after the line naming `lym loom call-rules`, restore what this reader does about the tmux-tier rule, as PATTERN-one-job-text lets a text say of its own reader. For example: \"Where the rule on a whole run of the tmux tier offers asking the operator, never ask: name the package's or the one test's run that counts as the proof.\" Leave the rule itself in the spec. Also add one line under `## Design decisions` in _lym/landing/summary.md naming the run post's own next step."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/loom/loom-template-arbiter.md:82
    summary: "The arbiter is told the brief's \"decide step bind[s] you\" and that its \"What to do\" section \"does not\", but the decide step is step 2 inside \"What to do\" (bouncer-template-escalation.md:33-38), so the two halves of the sentence contradict each other."
    fix: "Replace lines 82-83 of loom-template-arbiter.md with: \"The escalation brief's materials and its refusal text bind you, and the verbs its decide step names are the ones that close the segment; the rest of its `What to do` section is the parent's procedure and does not bind you.\""
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/loom-run-calls-spec.md:445
    summary: "The spec exempts the arbiter only from the parent's section. Its general sections still word steps for the parent alone, such as asking the operator for a tmux-tier run, `decision replace` and `lym board upsert --record-file`, while the arbiter template says to hand on and to run only its repair verbs. Neither text says which general rules bind the arbiter."
    fix: "In the spec's `## The arbiter at a review escalation` section, after \"The parent's section above does not bind it.\", add one sentence: \"Of the sections above, its prompt's repair verbs and hand-on rule decide what it runs: where a rule there names a step only the run's parent takes, such as asking the operator, `lym loom decision replace` or `lym board upsert --record-file`, the arbiter hands on instead.\""
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/role-review-request.md:9
    summary: "The file says each request line names \"the files the table's reads column names\". That column lists the board entry, the calls you settled, the decision record and the sealed expectation, which the deleted texts never listed among what the line names. The discussion request's mention of the round is also dropped."
    fix: "Replace lines 8-9 of role-review-request.md with: \"The line names the slug, the round where the request has one, the ask number, the deadline and the answer verb with its `--ask` filled in, and the path of the step's own file: the record, the round's review and fixer report, or the judgement file.\""
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/jobtexts_test.go:208
    summary: "Commit 5798a12's message says \"The phrase table gains a row for each part of the spec\". The spec has five sections, and the diff adds rows for only three of them; the parent's and arbiter's sections have none."
    fix: "Commits are not amended, so make the claim true: in `jobPhraseRows`, add two rows owned by `specs.LoomRunCallsSpecName`. One is for the parent's section, with a phrase such as \"settle the round in this order\". The other is for the arbiter's section, with a phrase such as \"the parent's section above does not bind it\". Check that each phrase appears in no other scanned text."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/bouncer/bouncer-fragment-decision.md:2
    summary: "The leading comment says the detail goes in the brief's cause_detail marker \"after the cause list\", but the diff removed the brief's cause list."
    fix: "In bouncer-fragment-decision.md line 2, replace \"after the cause list\" with \"after the cause line\"."
---

### [BLOCKING] No phrase row for jobs 16 and 17

**Location:** `contracts/stencils/jobtexts_test.go:208`

**Issue:** `pattern/PATTERN-one-job-text.md` says: "The change that merges a job's copies into one text adds the job's row."
This change merges job 16's three request files into `role-review-request.md`.
It also leaves job 17 standing only in `role-findings.md`, by removing the rule from `orch-role.md`, `autonomy-kind-run-notice.md` and `friction-template-reflection.md`.
The phrase table gains rows only for the spec, so nothing holds off a new copy of either job.
The constraints section makes every breach of a listed PATTERN entry BLOCKING.

### [MEDIUM] Run-post reader now told it may ask the operator for a tmux-tier run

**Location:** `contracts/stencils/autonomy/autonomy-kind-run-post.md:2`

**Issue:** The old run-post said "Never ask the operator for a whole run of the tmux tier on a hub under the `go` scoper: name the package's or the one test's run that counts as the proof."
That instruction is a level-bound autonomy text: commit 382252259 says "the level-bound rules live in the module's stencils".
The board entry says the work "is built over the autonomy rules as the tasks filed from the Sketch `autonomy-full-module` leave them".
The study's job 3 left the orch's own next step open.
The spec, `loom-run-calls-spec.md` "Who settles a call", now gives the role-run-calls variant, "The run's parent asks the operator for that run", and the run post points at it.
The change description lists the move of the tmux rule but not this reversal.

### [LOW] Arbiter's binding sentence contradicts the brief's layout

**Location:** `contracts/stencils/loom/loom-template-arbiter.md:82`

**Issue:** The decide step is `{{.decide_options}}`, step 2 of the brief's `## What to do`.
The arbiter is told the decide step binds it and that `What to do` does not.

### [LOW] The spec does not say which general rules bind the arbiter

**Location:** `contracts/specs/loom-run-calls-spec.md:445`

**Issue:** The arbiter reads the whole spec (`loom-template-arbiter.md:53-54`).
The tmux bullet's next step is the parent's ("asks the operator"), while the arbiter template says to hand on (`loom-template-arbiter.md:73-74`).
The recording section offers `decision replace` and `board upsert --record-file`, which are no repair verbs of the arbiter's.
The old arbiter text named exactly which lines bound it.

### [LOW] role-review-request overstates what a request line names

**Location:** `contracts/orchrole/role-review-request.md:9`

**Issue:** The request line names the step's own file, not the board entry, the calls you settled or the sealed expectation.
The discussion request's line also named the round, and the merged sentence drops that.

### [LOW] Commit message claims a phrase row for each part of the spec

**Location:** `contracts/stencils/jobtexts_test.go:208`

**Issue:** Three rows cover three of the spec's five sections.
The change description says "three rows" and is accurate; the commit message is not.

### [NIT] Stale "cause list" in the decision fragment's comment

**Location:** `contracts/stencils/bouncer/bouncer-fragment-decision.md:2`

**Issue:** The brief now holds one cause line and a pointer to `lym loom call-rules`.

## Rejected

- lens:code-correctness F1, the `request_unpointed` fallback missing `role-review-request.md`: the pointer line renders whenever any of the three review requests is on, and it names all three mail tags (`orch-role.md:56-58`). A review mail therefore never falls to the fallback while any review request is on. With all three off, the file's table, which opens the body, names each tag.
- lens:code-scope finding 2, job 15's writer-side lines in `darn-template-write.md` and `sampler-template-agent.md`: those lines tell their writer what it does when the record refuses an entry. PATTERN-one-job-text allows that ("A text may say what its own reader does about a rule"), and the study's job 15 names only `parent-directive-run-parent` as the copy that shrinks.
- The drop of the brief's guard against accepting over an open design-wrong finding unless an operator decision covers it, and of its "at cause `budget`, decide nothing" rule: row 8 settles in favour of the role text, where the run's parent settles every call itself. Both rules rested on the brief's operator-decision-only reading, and the spec's parent section keeps the report of an accept over an open BLOCKING finding. This is no finding.
- The arbiter's extra round is no longer named in `role-run-calls.md`: the old line only stated that the arbiter may grant it. `orch-role.md` still tells the orch that a round held after its extra round comes to it, and the spec's parent section gives the parent its options at the hard cap. No rule the orch acts on was lost.
- The decision-cause note "it reaches you only as a hand-on": the spec's "Who settles a call" says the arbiter settles first and hands on the rest, which carries the same fact.
- The tent way forward dropped from `role-findings.md`, `orch-role.md`, `autonomy-kind-run-notice.md` and `friction-template-reflection.md`: `tentedRefusal` in `internal/selfreportcli/cli.go:45-47` names the same board-note way forward. Both readers of "each defect or hub config stop you settle", the orch and the forward file of `autonomy-kind-run-notice`, have `role-findings.md` beside the role.
- Reaching `lym loom call-rules`: the verb resolves the hub from any worktree, skips the loom-run pre-run as `description-rules` does, and an existing hub gets the new spec from the root seed pass. That covers the arbiter (read-only `lym` commands are allowed), the brief's fork, the orch and a non-orch run parent.
