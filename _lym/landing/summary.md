# State the rules writers and reviewers share once each

Several rules that a writing agent follows and its reviewer checks were written out in each agent text that needed them, and the copies had drifted apart.
This change gives each of them one shipped text, which the other texts include or point at, as `docs/research/one-instruction-per-job.md` proposes for its jobs 1 to 3 (stencil side), 5, 6, 20 and 21, with row 10 of its first table.
Each reader keeps only what it does about a breach.

## What changes

- **What a run is refused** (jobs 1 to 3): changing its own board entry, filing or promoting a task, a hub-wide config write and a whole run of the tmux tier.
  `loom-fragment-run-limits` states the four limits and who acts in the run's place.
  The Discussion, plan and darn writers, the sampler, the Discussion, plan and code rubrics, `burler-review-format` and the arbiter include it.
- **The change description** (job 5, row 10).
  `loom-final-summary-spec.md` gains a `## Content` section (the reader, the title, the body, the tooling's names to leave out, figures, credits) and a section on a beam's description.
  Its validation list now names the 72-character title cap and the body checks `summaryparser.ValidateDescription` already makes.
  A new read-only verb, `lym loom description-rules`, prints the hub's copy of the spec.
  It is added to the read-only allowlist in `internal/shellguard` and skipped by the loom pre-run, so it needs no run.
  The Describe session, its reviewer, the beam describer and the orch's `role-beams.md` run the verb, and the darn writer and the code rubric read the spec by path.
  The conflict-resolution stencil and the arbiter's fix rules include `loom-fragment-tooling-names` instead of their own wording.
  `internal/mergeresolve` now reads the conflict stencil through `stencilstore.ReadForEngine` so that include resolves.
- **How a plan is written** (job 6).
  `loom-fragment-card-claims` holds what every card keeps: claims read in the code, cards against each other and the overview, what a card deletes or narrows, an aggregate goal and a prescribed refusal.
  The cards block and the Plan-Review rubric include it, and the rubric keeps one bullet on what a breach's finding names.
  `loom-fragment-rename-mechanic` holds the `## Rename mechanic` section; the cards block includes it and `loom-plan-spec.md` names it.
  The format block's "What a card is" gains when a stencil card carries a test, and the plan spec points at the block.
  The Discussion writer and its rubric point at the discussion spec's "A bug entry's record" instead of retelling it.
- **What a design agent may write** (job 20).
  `loom-fragment-design-write-limits` replaces the two drifted lists in the Discussion writer and the raddle agent.
  Each engine's `subagent-lookups` block now says what a lookup prompt carries and why a fork does not serve, which three writers had each added after it.
- **A raddle split's bounds** (job 21).
  The raddle stencil keeps how to weigh a split and points at `raddle-proposal-spec.md` for each field's form and what its checks refuse.
- **Guards.**
  `jobPhraseRows` in `contracts/stencils/jobtexts_test.go` gains a row per merged job, so each job's telling phrase fails outside its owner.
  `repeatedLineList` drops or lowers the entries the merges emptied.
  The study's preamble and its index entry record what is settled.

## Design decisions

- **Readers without a specs path run the verb.**
  The study has the description stencils read the spec by path.
  The Describe, Describe-review and beam-describe stencils get no `specs_dir` value, so they run `lym loom description-rules`, which is one call and needs no new marker in three Go callers.
- **The title cap holds for every description**, as the study recommends: the validator already enforced it, and the spec now states it.
- **The tmux-tier rule stands in two places**, as the study recommends: the stencils' copy is in `loom-fragment-run-limits`, and the orch's copy waits for the later work on calls on a run.
- **No output-files marker for the design write limits.**
  The fragment says "the output files this prompt names", and each includer names its own files beside it, so no table in Go fills a new marker.
  The fragment takes the `loom-` family name, `loom-fragment-design-write-limits`, beside the other loom fragments.
- **A rubric includes its fragment**, now that rubrics resolve includes.
  The run-limits phrase row matches "refuses a run's agent that creates or promotes", since the board skill states "only the operator decides what becomes a task" for its own reader.

## To check by hand

- A lens fork reads `loom-rubric-discussion-review.md` and `loom-rubric-plan-review.md` raw from the stencils directory, so it sees the bare include lines of `loom-fragment-run-limits` and `loom-fragment-card-claims`, not their text.
  The writer it serves carries both rules in its own prompt.
- The beam describer and the Describe sessions must be able to run `lym loom description-rules` where they run; check that the beam describer's session can reach the hub's specs directory.
- `loom-template-discussion` now reaches `loom-fragment-run-limits` and `loom-fragment-design-write-limits` at the second level of includes, through `loom-template-discussion-chair`; neither fragment includes another.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
