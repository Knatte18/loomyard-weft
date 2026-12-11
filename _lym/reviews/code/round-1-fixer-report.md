---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed clause that the red-then-green order came from the fixer alone was not kept: the ts fixer's prompt holds the red-check rule, so the report names that instruction as the cause."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

Commits `c324ddf20` and `d2136ee8f` change `docs/research/typescript-hub-trial.md`.
The edits to `_lym/landing/summary.md` are left uncommitted, as a record under `_lym`.

- F1: the findings section now says each finding "was filed" as a note.
  The `ts-tier-go-notices` bullet names the task it was merged into, as `lym board get` shows it.
  The change description's sentence on slugs now says "was filed under" too.
- F2 (fixed differently): the Test reach row names the fixer's two gate calls on `src/top.test.ts`.
  The paragraph under the table gives their results and says they were not lym's red-first check.
  The two gate run records and the `ts` fixer transcript match.
  The review proposed saying the order came from the fixer alone.
  That reads as the fixer's own initiative, and its prompt required the red run.
- F3: "What ran" says the session writing the report seeded the repository, ran the pre-push checks,
  watched the run read-only and wrote the report and notes.
  The transcript of this task's writer session holds the `npm install`, `tsc` and `vitest` call.
- F4: the farm bullet of the change description gives the unpaired hub as the cause seen,
  and marks the system-Node refusal as read from the code.
- F5: "What ran" names the mid-run `beam.window_placement: same` change as a display choice the run did not need.
  The review left the reason unverified, and I found none recorded.
  The setting's template comment in `internal/dobbyengine/template.yaml` shows it only places the task's terminal window.

No test was added or changed.
`lym gate test ./internal/lymcwd`, `lym loom lint-comments` and `lym loom validate-description` pass.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the change description still said each finding "is filed under" its slug: fixed.
- fix-code-consistency, LOW, the added sentences split the orch sentence from the config paragraph: fixed.
- fix-proposal, LOW, "from the fixer alone" misstates why the fixer showed its test red: fixed.
- fix-proposal, LOW, the change description still said "is filed under": fixed, the same finding as the first consistency one.

## Disputed

## Deferred

## Rulings
