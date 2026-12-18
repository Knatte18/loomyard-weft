```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to a goal point of the board entry.

**Decisions.** The record's Goal is the answer key, and it has no `Added after Discussion` entries.
- **G1:** content that more than one kind of reader needs lives in one shared shipped file or in code, and each reader loads or points at it.
- **G2:** a skill may keep content that only its own readers need.
- **G3:** board-policy is split into short shipped files by topic, each loaded only where needed.
- **G4:** rules that lym already enforces in code are cut.
- **G5:** jobs 18, 19 and 22 of `docs/research/one-instruction-per-job.md` are each stated once, as the study's shared texts give them.

**Changes and what each traces to**

| Change | Traces to |
| --- | --- |
| C1. Five topic specs in `contracts/specs/board-policy-*-spec.md`, registered in `specs.go`, with `specs_test.go` rows | G3 |
| C2. `internal/boardcli/policy.go`: the `policy` group, `withIntakeRules` and `specHubOf`. Also `cli.go` wiring, the `picklists.go` refactor of the entry-types resolver into `specHubOf`, and `boardcli/doc.go` | G3 and G5 (job 18 asks for the `lym board intake rules` verb). The helper extraction is forced by C2: entry-types and the policy and intake verbs share it, so there are two real call sites. Its wording changes ("the rule set" becomes "the rules"), and no test asserts the old message. |
| C3. `internal/heddleengine/board-policy.md` becomes an index, plus the skill description in `target.go`, the `heddleengine/doc.go` paragraph, `pattern/PATTERN-heddle-instructions.md` and the `docs/overview.md` board paragraph | G3 for the index; the doc edits are forced by C3 |
| C4. Two rules cut: "never runs and is never promoted" for a `user` note, and "a started run's task is frozen" | G4. Code enforces both: `checkUserLabel` (`internal/boardengine/userstep.go:32-38`) and `RunLockedError` (`internal/boardengine/runlock.go:103-108`), whose message also gives the "new finding is its own note" way forward. |
| C5. `board-intake-spec.md`, with pointers from `role-intake.md`, `beam-template-intake.md`, `autonomy-kind-intake.md` and the `ly:board` skill's Intake section | G5 job 18 and G1 |
| C6. `board-policy-operator-word-spec.md`, with pointers from `orch-role.md` (the go-ahead bullet and the chat-decision opening) and `role-triage.md` | G5 job 19 |
| C7. The shipped `lym-build-places` entry in `shipped.json`, its `store_test.go` row, and removal of the build ban from both engines' `edit-directive.md` and from `orch-role.md` | G5 job 22 ("it fits heddle's `agents-file` target, and both copies go") |
| C8. `internal/stopclass/actions.go` enforcement constants and the `docs/overview.md` settlement-table rows | Forced by C1, C5 and C6: each row's text now stands in the spec |
| C9. Phrase rows in `contracts/stencils/jobtexts_test.go` | Forced by PATTERN-one-job-text: the change that merges a job's copies adds the job's row |
| C10. The study's preamble (`status: acted-on`, outcome) and its `docs/research/README.md` entry | Forced by PATTERN-research-preamble |

**Decisions and the changes that build them**
- G1: C5, C6, C7, and C1 with C3. There is one partial gap, finding 1 below.
- G2: C3 (the autonomy paragraph stays), and the `ly:board` skill keeps the verbs' payloads.
- G3: C1, C2, C3.
- G4: C4.
- G5: job 18 by C5, job 19 by C6, job 22 by C7.

No change traces to nothing: every change that does not build a goal point is an edit forced by one that does. No commit carries a `Pattern-Departure:` trailer, and none is needed.

**Findings**

1. LOW · scope · `plugins/ly/skills/board/SKILL.md:283-284`. The skill keeps a copy of the intake spec's rule that an issue waiting for vetting stays off the board, `import` refuses it and `close` refuses it from the intake agent's strand. That is a copy left in the skill, which G1 rules out.
   Evidence: `contracts/specs/board-intake-spec.md:17` reads "It stays open on GitHub and off the board: `import` refuses it, and from the intake agent's strand `close` does too." The skill's diff hunk (lines 283-284) reads "stays off the board: `import` refuses it, and from the intake agent's strand `close` does too."
   It may count as verb behaviour the skill keeps under job 18 ("The skill keeps the verbs' payloads"), so LOW.
2. NIT · scope · `contracts/stencils/beam/beam-template-intake.md:409`. The intake agent's prompt still defines a waiting issue as one that "holds text from an account the hub does not trust", while `board-intake-spec.md:15-16` owns that definition. The stencil otherwise points at the spec's section for the intake agent.

Tool calls:
1. Grepped for the old and new entry-types refusal message. My context did not show whether any test asserts the message that `specHubOf` rewords. None does.

I created no throwaway repositories.
