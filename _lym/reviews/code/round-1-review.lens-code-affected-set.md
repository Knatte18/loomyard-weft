```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced everything the diff's changes force outside the lines they touch.

**Per change, the set found and whether it is covered:**
- **`loom-fragment-run-limits`, included by 9 texts.** The readers are the Discussion, plan and darn writers, the sampler, the three rubrics, `burler-review-format` and the arbiter; every include resolves within the depth limit.
  - Covered: the plan writer, the Discussion writer, the sampler, the arbiter, the burler review-file format, and the Discussion and plan rubrics.
  - Not covered: the darn writer and the Code-Review rubric. Their own-entry route contradicts the fragment's timing (F1).
- **The final-summary spec's `## Content` section, the new verb and the readers pointed at it.**
  - Covered: the Describe session, its reviewer, the beam describer, `role-beams`, the darn writer and the code rubric. The verb's pre-run is skipped, and its hub resolver matches the existing `beam triage-rules` resolver. `docs/overview.md` adds the verb to its list, and `internal/loomcli/doc.go` covers it.
  - Not covered: the per-verb prose in `docs/overview.md` (F4).
- **`shellguard` read-only allowlist.** Covered: the refusal text is generated from the map, no test asserts it word for word, and `internal/shellguard/doc.go` says "the listed reads" in general terms.
- **Card rules moved to `loom-fragment-card-claims` and `loom-fragment-rename-mechanic`.**
  - Covered: the plan writer, the part writer and the parts chair all reach both fragments at level 2. The plan rubric is covered.
  - Not covered: the readers of `loom-plan-spec` (F2) and the copy in `internal/planparser/join.go` (F3).
- **`loom-plan-spec` "What a card is" pointer.** Covered for readers that carry `loom-block-plan-format`. Not covered for `webster-template-plan-fix` (F2).
- **`loom-fragment-design-write-limits` and the engine `subagent-lookups` blocks.** Covered: the Discussion writer, the raddle agent, the plan writer, and both engines' copies of the block. The `## What you may write` heading in `loom-template-discussion-advisor.md:56` is a different job (the advisor's notes file), so it is not a copy.
- **Raddle stencil pointing at the proposal spec.** Covered: every form and check the stencil removed (`&lt;N&gt; runs`, `&lt;N&gt; changed lines`, `not four darns`, `crosses the &lt;name&gt; boundary`, `profile-not-allowed`, `depends-missing`, `depends-landed`, `parts-over-bound`, `darn-over-size`, never `tapestry`) is in `contracts/specs/raddle-proposal-spec.md`.
- **The conflict stencil read through `ReadForEngine`, and the arbiter-fix fragment including `loom-fragment-tooling-names`.** Covered: `internal/shedarbiter/prompt.go` `editScope` reads through `ReadForEngine`, and `internal/mergeresolve/spec.go` was changed.
- **The `markers_test` anchor move, `rubric_test` seeding and the `repeatedLineList` entries.** Covered: every count moves down or is removed, and none is raised. The `decision_record_path` marker sits under Step 5.
- **Commit messages.** Covered: no trailers are needed, and the claims match the diff. No PATTERN changes were declared, so there is nothing to land.

**Findings:**

- **F1. MEDIUM, design.** Location: `contracts/stencils/loom/loom-fragment-run-limits.md`, own-entry bullet (diff 010, fragment lines 238–240).
  - Summary: the fragment says a step that would change the task's own entry "is left out only once the run's parent records its drop". The darn writer is told to "leave it out from the start" (`contracts/stencils/darn/darn-template-write.md:103`). The Code-Review rubric treats a step left out before the record carries the entry as an unrecorded parent correction (`loom-rubric-code-review.md:154–160`). So the fragment generalises the plan writer's wait-for-the-record timing to readers that legitimately leave the step out at once.
  - The sampler gets the same parent-only route, although it records operator calls itself with `lym loom decision add --by operator` (`sampler-template-agent.md:40`).
  - Fix: state only that the step is never made and that its drop is recorded by the parent (an `Added after Discussion` entry, or a ruling once Code-Review has run). Leave each reader to say when it leaves the step out.
- **F2. MEDIUM, consistency.** Location: `contracts/specs/loom-plan-spec.md:435` and `:25-26, :240`.
  - Summary: the skeleton's `&lt;the canonical section above, verbatim&gt;` now points at nothing, because the block it meant was removed.
  - The new pointers name `loom-fragment-rename-mechanic` and `loom-block-plan-format` only by name, as "which the plan writer's prompt carries". Some readers of the spec do not carry them. The plan fixer (`contracts/stencils/webster/webster-template-plan-fix.md:26` reads the spec for the card format) can no longer reach the rename section's verbatim text or what a card is.
  - Fix: replace the placeholder with a pointer to `loom-fragment-rename-mechanic`, and give each pointer the deployed path under the hub's stencils directory.
- **F3. LOW, consistency.** Location: `internal/planparser/join.go:37-45`, against `contracts/stencils/loom/loom-fragment-rename-mechanic.md`.
  - Summary: the fragment's leading comment says its fenced section is the text `internal/planparser` writes "word for word". No test holds `canonicalRenameMechanic` equal to the fragment, and no test held it to the earlier copy in the spec either. A later edit to one silently diverges from the other.
  - Fix: add a tier-0 assertion comparing the two, or drop the "word for word" claim.
- **F4. NIT, consistency.** Location: `docs/overview.md:1521`, against `:1791`.
  - Summary: `description-rules` joins the loom verb list, but the loom section's per-verb prose, which describes `output-paths` (`:1791`), says nothing about what the new verb prints or that it needs no run.
  - Fix: add one sentence beside the `output-paths` paragraph.

**Tool calls:**
1. A grep over tests, docs, `pattern/` and contracts for assertions of the read-only refusal text, for docs naming `output-paths`, and for references to the removed spec and stencil text. My context lacked the callers outside the diff.
2. Reads of `loom-template-discussion-advisor.md:50-75`, `docs/overview.md:1782-1800` and the read-only notes in `internal/shellguard/doc.go`. I needed to know whether the advisor's write section is another copy of job 20, and to see the overview's per-verb prose.

I created no throwaway repositories.
