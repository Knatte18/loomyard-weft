---
round: 1
focus:
  - "internal/burlerengine/prompt.go fixScopeRules, pathspec commit: does following `git commit -m <message> -- <paths>` literally, after `git add -- <path>` for new files only, commit exactly the finding's changes and succeed for each shape of change (a removal by `git rm` or plain `rm`, a rename naming old and new path, a new file inside a group, a pathspec commit while a merge is in progress)? Settle the doubtful shapes by git behaviour, not by reading."
  - "Same text, the `lym gate test --guards` call: read internal/gatecli (tiers.go, scope.go, doc.go) and settle whether this call, with no --tier, really runs the repository-wide guard issue #447 names (the file-length guard in cmd/lym) for a fix that changed other packages."
  - "Same text, cases the gate wording must still cover: a fix that changed no Go package (stencil, markdown, config only), a call that answers done: false, and a repository under each scoper the config allows. Does the instruction `Under a scoper that refuses --guards, run the call without it` let a fixer know when that applies and what to run, and does `packages the fix changed` hold for a non-Go scoper?"
  - "Does the rest of the composed fixer prompt (the fix step, the self-check step, discipline and directive stencils under contracts/stencils/burler, and the group-commit paragraph) agree with the new definition of green and the new commit rule, or does another passage still name a different gate or commit form?"
  - "Scope: is there another fixer or committing agent instruction (in code or contracts/stencils) that carries the same two defects the decision record describes and was left unchanged, or a doc besides internal/burlerengine/doc.go that describes the changed commit or gate rule?"
  - "internal/burlerengine/prompt_test.go TestComposePrompt_FixScope and its comment: do the two added assertions check what the comment claims for both halves of the fix, and would they fail if the rule they name were dropped or inverted?"
---

Seeded from the decision record (issues #447 and #448) and the single commit 1019356d3, which touches `internal/burlerengine/{doc.go,prompt.go,prompt_test.go}`. There is no plan, so the per-card check has nothing to run against.
