```yaml
lens: code-affected-set
outcome: reported
```

Every change and what reads it:

- **New spec `loom-run-calls-spec` and its registry entry** (`specs.go`): read by `specs_test.go`, which is covered (commit 1d560fe). The phrase table reads it too, but only partly: see F1.
- **New verb `lym loom call-rules`** (`callrules.go`): covered by the `cli.go` pre-run skip, `AddCommand`, `doc.go`, `docs/overview.md`'s verb list and its prose. Its readers all point at it: the brief, the arbiter, role-run-calls, the run-parent block and autonomy-kind-run-post. No verb test, but `description-rules` has none either.
- **Three role files merged into `role-review-request.md`:** covered by `orchrole.go` embed and map, `orch-role.md`'s pointer and comment, `removedRoleFiles` plus `prompt_test.go`, and `jobtexts_list_test.go` (entry dropped). No phrase row was added for this job (F1). One sentence of the new file is wrong (F6).
- **role-run-calls lost its closed-scope and cause sections:** no reader still names the "A closed scope" heading (grep finds it only in the study). orch-role:191 still keeps the "report in your pane" rule. Covered.
- **Escalation brief lost its cause list and operator-decision rule:** the decision fragment's leading comment still says "after the cause list" (F3). The arbiter template's binding paragraph contradicts the brief's layout (F5). The Go strings in `bouncerdecision.go` (`answerRoute`, `decideVerbs`) and `bouncerstalemate.go` agree with the spec. Covered.
- **Decide fragments lost "On the ground of the operator decision you applied":** no test asserts that wording. Covered.
- **Arbiter's per-cause rule moved to the spec:** the arbiter's binding statement left gaps (F5, F7).
- **Run-parent block of the parent directive shrank:** the run_parent marker in `parentdirective.go` is unchanged. Covered.
- **autonomy-kind-run-post lost its decision rules and its tmux line:** the spec now says the opposite for this reader (F4).
- **Tent way forward dropped from role-findings, orch-role, run-notice and friction:** the `tentedRefusal` text in `internal/selfreportcli/cli.go:45-47` names the same way forward. Covered.
- **Phrase table rows and repeated-line list:** see F1 and F2.
- **Research preamble and README outcome:** both updated together. Covered.

Findings:

- **F1 — BLOCKING, design.** Location: `contracts/stencils/jobtexts_test.go:191-208`. Jobs 16 and 17, and the per-cause rules of job 14, were merged into one text each without a phrase row in the table, which breaks `PATTERN-one-job-text`.
  - Evidence: `pattern/PATTERN-one-job-text.md` says "The change that merges a job's copies into one text adds the job's row."
  - The three new rows cover only the spec's causes, who settles a call, and recording a call.
  - `role-review-request.md` (job 16) has no row, `role-findings.md` (job 17) has no row, and neither do the spec's parent and arbiter sections, which are job 14's per-cause rules.
- **F2 — LOW, consistency.** Location: commit 5798a12, its message body. The message says "The phrase table gains a row for each part of the spec." The spec has five `##` sections (`contracts/specs/loom-run-calls-spec.md`), and `jobtexts_test.go:191-208` adds three rows. The change description's "three rows" is the accurate account.
- **F3 — LOW, consistency.** Location: `contracts/stencils/bouncer/bouncer-fragment-decision.md:2`. The leading comment still says the detail goes "after the cause list". The diff removed that list from `bouncer-template-escalation.md`, whose line 13 is now a single cause line.
- **F4 — MEDIUM, decision.** Location: `contracts/specs/loom-run-calls-spec.md:365-367` and `contracts/stencils/autonomy/autonomy-kind-run-post.md`. The diff removed the run-post's "Never ask the operator for a whole run of the tmux tier on a hub under the `go` scoper". The spec it now points to says "The run's parent asks the operator for that run".
  - So the same reader of a run post is now told the opposite of the autonomy rule the board entry says to build over ("as the tasks filed from the Sketch `autonomy-full-module` leave them").
  - Neither the summary nor the commit message names this reversal.
- **F5 — LOW, consistency.** Location: `contracts/stencils/loom/loom-template-arbiter.md:82-83`. The arbiter is told the brief's "decide step bind[s] you" but its "What to do" section "does not". The decide step is step 2 inside "What to do" (`bouncer-template-escalation.md:33-38`). The old text kept these apart ("Its decide options still name the verbs").
- **F6 — LOW, consistency.** Location: `contracts/orchrole/role-review-request.md:9-10`. It says each request line names "the files the table's reads column names".
  - The deleted texts said only that the line names the record's path (discussion review), the round's own review and fixer report (code review), or the judgement file (drift judge).
  - The reads column adds the board entry, the calls you settled, the decision record and the sealed expectation, which the old texts did not list among what the line names.
  - The discussion line also named "the round", which the new sentence drops.
- **F7 — LOW, consistency.** Location: `contracts/specs/loom-run-calls-spec.md:352-367` against `loom-template-arbiter.md:53-54` and `72-74`. The arbiter is pointed at the spec, and the spec exempts it only from the parent's section.
  - So "Who settles a call" and "Recording a call" read as binding the arbiter, but their wording is for the parent: "The run's parent asks the operator for that run", `decision replace`, and `lym board upsert --record-file`.
  - On the tmux rule, the arbiter template says to hand on.
  - The old arbiter text listed exactly which rules bound it; the new pair never says which of these general sections it follows.

Tool calls:

1. Grep for `description-rules` and for the removed section names across the repository. The manifest had no list of the verb's doc and caller sites, and no search for stale headings.
2. Grep the tests for removed wording, and for every `call-rules` reference. My context had no test-side search.
3. Grep for `description-rules` verb tests, the arbiter's readers of the brief, and the run_parent marker. I needed these to know whether a test or Go reader is left wrong.

I created no throwaway repositories.
