# State the test-economy rule once, in a shipped stencil fragment

The rule that a repository keeps few broad tests, and adds a test only for behaviour no existing test covers,
was written out separately in a PATTERN entry, the plan cards, several review rubrics, the fix briefs and the lens texts.
The darn writer and the darn bug passage did not carry it.
It holds for every repository, so it now ships in `contracts/stencils/loom/loom-fragment-test-economy.md`,
under a `## Test economy` heading, and the other texts include it or point at it.

- Briefs that write, plan or fix tests include the fragment: the darn, plan and discussion writers,
  the webster and weaver implementers, the burler, gate, verify and landing fixers, and the sampler agent.
- The plan, code and discussion rubrics, the fix-check rubric, the hardener rubric, `refusal-spec.md`,
  the `lenses` defaults and `PATTERN-test-speed` point at it and keep only what is their own.
  `PATTERN-refusal-way-forward` reaches it through `PATTERN-test-speed`.
- The darn bug passage now says a failing case goes into an existing test of the broken behaviour where one exists.
- `docs/research/one-instruction-per-job.md` and its index entry record that the study's test-economy job landed.

## Design decisions

- One fragment holds both halves: which tests a change adds, keeps or merges, and what a review raises about them.
  Writers therefore read the review list too, and every reviewer gets the whole list, including the static-prose and expected-value rules.
- A brief that includes the plan-cards block includes the fragment itself,
  because an include inside a block would resolve two levels deep and is not read.
  For the same reason the discussion writer gets it from `loom-template-discussion-chair.md`.
- Rubrics point by path instead of including.
  The fix-check rubric takes no markers, so it names the file relative to its own stencils directory.
  The lens texts name the stencil and tell the agent to get its path from `lym stencil list`.
- The hardener rubric now carries the `stencils_dir` marker, and keeps its own rule that a fault found by a drive carries a regression test.
- The code rubric keeps its own MEDIUM cap for an untested critical behaviour.

## To check by hand

- The Discussion-Write lens review reads `loom-rubric-discussion-review.md` unfilled,
  so its two test bullets show a literal `{{.stencils_dir}}` path.
  Check that the writer and its lens forks apply the rule from the copy included in the writer's prompt.
- The fragment does not reach every agent that may change tests:
  `loom-fragment-arbiter-fix.md` allows edits to tests and neither includes nor points at it.
  Check that this gap is acceptable.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
