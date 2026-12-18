---
round: 1
focus:
  - "Scope against the answer key: the record's Goal asks that board content needed by more than one reader (skill and stencil) lives once in shared shipped files or code, and that board-policy is split by topic with code-enforced rules cut. Check contracts/specs/board-policy-*-spec.md, board-intake-spec.md, internal/boardcli/policy.go and internal/heddleengine/board-policy.md: is each board text stated once, with no copy left in plugins/ly/skills/board/SKILL.md, contracts/orchrole/*.md or the stencils?"
  - "Jobs 18, 19 and 22 from docs/research/one-instruction-per-job.md: does the diff give each exactly once, as its shared texts give them, and do the edits to that report and docs/research/README.md match what landed?"
  - "Cuts of what lym enforces in code (board-policy.md, internal/stopclass/actions.go, internal/boardcli/picklists.go): is every removed rule really enforced in code, and does any remaining text still describe a removed rule?"
  - "Registration and loading of the new specs (contracts/specs/specs.go, specs_test.go, internal/heddleengine/shipped.json, target.go, store_test.go): are all new files registered and loaded where needed, and do the tests still check what they say?"
  - "Declared PATTERN changes (pattern/PATTERN-heddle-instructions.md) and docs (docs/overview.md, doc.go files): did the declared changes land and do they agree with the code?"
  - "Edit-directive removals in contracts/stencils/engine/{claude,codex}/edit-directive.md and the stencil edits (autonomy-kind-intake.md, beam-template-intake.md): are they within scope, and does jobtexts_test.go cover the changed paths?"
  - "Comment-convention compliance and the repository's own rules for the new Go code in internal/boardcli/policy.go and contracts/specs/specs.go."
  - "Commit messages and departures: does each commit message describe its change, and is any departure from the answer key stated?"
---

Seed focus for round 1 covers the whole committed diff. The decision record's Scope, Decisions and Acceptance criteria sections are empty, so the Goal section is the answer key.
