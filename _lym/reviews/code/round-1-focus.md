---
round: 1
focus:
  - "`internal/raddleparser/check.go` `depends-missing`: settle whether the shared-package test matches the board entry's three sources (run in flight, released task, another split's draft), and whether the `cost_line` names-the-task escape lets a part skip the edge the entry requires."
  - "`internal/raddleparser/check.go` `depends-landed`, `cost-line-sum` and `darn-over-size`: settle whether each matches the board entry (landed task or project; line count equals the sum of package lines; the size cut), and whether the parse of `<N> changed lines` and the 2,000 cut handle a missing, malformed or boundary value."
  - "`criterion-cut` and `risk-cut`, with `internal/discussionparser/partsplice.go`: settle whether a bullet carried whole passes and a cut one is refused, including the indented paragraph after a blank line, and whether the splice rewrite keeps the record's other bullets intact."
  - "Raddle-File skipping the two edge checks (`depends-landed`, `depends-missing`): settle whether the skip is licensed by the board entry, which says each check refuses the proposal before filing, and whether any other path reaches filing unchecked."
  - "Slug check: the entry asks for a slug the board would refuse, checked before filing. The change description says `slug-invalid` already covers it. Settle whether the existing check refuses everything the board refuses, a collision with an existing entry included, or whether the diff leaves a gap."
  - "`internal/boardengine/raddlestore.go` `checkMergeKeepsDecisionIDs` and its call site in `board.go`: settle the refusal conditions (kept entry, done tasks, entries the same Sketch filed, Sketch's own entry), whether a decision id held by a kept sibling entry is counted correctly, and whether any merge path that does not run through lym is touched."
  - "`internal/loomcli/raddlecontext.go` changed-path context: settle how the changed paths and listed packages of open tasks are gathered, whether a failed read of a run's changes or a stored proposal is surfaced or silently dropped, and whether a draft's packages are included as the entry requires."
  - "Tests in `check_test.go`, `raddlefile_test.go` and `integration_test`: check against the Test economy bullet, in particular the new tests duplicating one another and the fixture and stencil-prose assertions."
  - "Docs: `contracts/specs/raddle-proposal-spec.md`, `contracts/stencils/raddle/raddle-template-agent.md` and `docs/research/raddle/raddle-stencil-tune.md` — check that each stencil or spec change keeps the rules the board entry did not ask to change, that the check names match the code, and that none names the tooling that wrote the change."
---

Seed set from the board entry (seven checks, second review seat excluded) and the commit range's five commits.
The slug check has no code change in the diff, so its coverage is the main scope question.
