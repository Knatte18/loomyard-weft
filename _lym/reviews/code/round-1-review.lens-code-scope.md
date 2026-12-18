```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: trace each change in the diff to the board entry's goal points and report what is untraced or unbuilt.

**Decisions** (the decision record alone; its `## Goal` holds the board entry, and it has no `Added after Discussion` entries)

- **G1:** state the calls on a run once each, as the study's shared texts give them. That covers jobs 14 to 17, the orch's side of job 3, and rows 8 and 9.
- **G2:** every stencil and orch text that states one of these calls today defers to the shared text instead.
- **G3:** build it over the autonomy rules as the tasks filed from `autonomy-full-module` leave them.

**Changes → decision**

- **C1.** New `contracts/specs/loom-run-calls-spec.md`, its `specs.go` registry entry and the `specs_test.go` names row.
  - Traces to G1 (jobs 14 and 15, job 3's orch side, row 8).
  - The test row is forced by the registry entry.
- **C2.** The `lym loom call-rules` verb: `callrules.go`, the skip in `cli.go`, the `doc.go` section and the `docs/overview.md` verb list and paragraph.
  - Traces to G1, since job 14's one text names the verb.
  - The docs are forced by the verb.
- **C3.** Escalation brief, `bouncer-fragment-decision`, and both `bouncer-fragment-decide-*` fragments.
  - Traces to G1 (row 8) and G2 (job 14).
- **C4.** `loom-template-arbiter`: the closed-scope bullet, the paragraph on which parts of the brief bind it, the per-cause rules, and a new read-list item.
  - Traces to G2 (jobs 14 and 15).
- **C5.** `parent-directive-run-parent` shrinks to one line.
  - Traces to G2 (job 15, whose study text asks for exactly this).
- **C6.** `role-run-calls.md` drops the copied rules and adds a pointer to the verb.
  - Traces to G2 (jobs 14, 15 and job 3's orch side).
- **C7.** `role-review-request.md` replaces the three request files. This includes `orchrole.go`, the pointer line and header comment in `orch-role.md`, `removedRoleFiles` in `prompt.go`, `prompt_test.go`, and the `repeatedLineList` entry.
  - Traces to G1 (job 16).
  - The Go, test and list edits are forced by the deletion.
- **C8.** The bug-filing texts: the bug line in `orch-role.md`, the tent lines in `role-findings.md`, `autonomy-kind-run-notice.md` and `friction-template-reflection.md`.
  - Traces to G1 and G2 (job 17, row 9).
- **C9.** `autonomy-kind-run-post.md` drops its scope-recording and tmux-tier lines and points to the verb.
  - Traces to G2 (job 15, job 3's orch side) and touches G3.
- **C10.** Three phrase rows in `jobtexts_test.go`.
  - Forced by `PATTERN-one-job-text`.
- **C11.** The outcome in `docs/research/README.md` and the study's preamble.
  - Forced by `PATTERN-research-preamble`.

No change is untraced, and the diff carries no `Pattern-Departure:` trailer.

**Decision → changes**

- **G1:** C1, C2, C3, C7, C8.
- **G2:** C3, C4, C5, C6, C8, C9. Partly unbuilt: job 15's writer-side copies are untouched (finding 2).
- **G3:** C9. It contradicts the autonomy rule it was meant to build on (finding 1).

**Findings**

1. **MEDIUM, scope.** `contracts/specs/loom-run-calls-spec.md:365-367` (section "Who settles a call").
   - **Summary:** the autonomy rule G3 says to build over is reversed, not kept.
   - **Evidence:**
     - The diff removes the run-post line telling the orch "Never ask the operator for a whole run of the tmux tier on a hub under the `go` scoper: name the package's or the one test's run that counts as the proof" (`autonomy-kind-run-post.md` old lines 8-9).
     - The spec, which that file now points to, says "The run's parent asks the operator for that run, or names the package's or the one test's run".
     - The study's job 3 lists this disagreement (the autonomy text forbids asking; the orch asks the operator) and leaves the orch's "own next step" open. The goal says to build on the autonomy rules as they stand.
     - The change description does not name the reversal.
   - **Fix:** either keep the autonomy rule's next step in the spec's tmux bullet (never ask the operator; name the package's or one test's run), or have the parent rule which next step wins.
2. **LOW, scope.** `contracts/stencils/darn/darn-template-write.md:90-92` and `contracts/stencils/sampler/sampler-template-agent.md:41`.
   - **Summary:** job 15's writer-side copies are not addressed.
   - **Evidence:**
     - The study's job 15 lists `darn-template-write:92-99`, `sampler-template-agent:41-43` and `parent-directive-parent:27-29` as copies on the writer's side, and says its one text is "a section of the run-calls spec".
     - The darn and sampler texts still state the closed-scope rule themselves ("Once a Code-Review round has run on this task, the record takes no such entry"), and neither names `lym loom call-rules`.
     - Mitigation: `PATTERN-one-job-text` lets a text say what its own reader does, which may cover these lines. The study's text names only `parent-directive-run-parent` as the copy to shrink.
   - **Fix:** either reduce the closed-scope sentence in each writer text to what its reader does and name `lym loom call-rules` for the rule, or record that the writer-side lines stay as the reader's own consequence.

Tool calls (one):
- Read `darn-template-write.md` lines 88-112, and grepped `sampler-template-agent.md` and `parent-directive-parent.md`. These are the job 15 writer-side copies, which my context had not read.

No throwaway repository was created.
