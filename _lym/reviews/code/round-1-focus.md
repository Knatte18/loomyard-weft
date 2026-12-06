---
round: 1
focus:
  - "internal/orchroute/runpost.go: does the rule resolve to the module only when all five D3 conditions hold, and fall back to the orch for a module-signed post, a beam or prime sender, and a run whose parent is another run? Does it ask stopclass.Decide and never compare a level?"
  - "internal/creelengine fallback.go, chase.go, fold.go, verbs.go: does a program-held question count as its asker's open question and hold the asker's turn end, is it never chased while program-held, and does the Fallback sweep move a stale post, forwarded or unread, to its fallback strand? Check the fold.go and verbs.go removals for lost behaviour."
  - "internal/autonomyengine module and relay: is the original settled unanswered when creel settles the forward unanswered (chases or holder-gone), and does the reply relay survive a restart through the internal/state record? Are entries removed once relayed or settled, and a reply to a gone asker dropped with a lym-settle event?"
  - "internal/autonomyengine forward file and stencils: is the quote fence longer than the longest backtick run, is the orch's stamp stripped from run notices, does each mail stay one line within creel's limit and carry the original's run and topic tags (none for a question), and does an instruction never name a step the row does not give the orch?"
  - "internal/dobbyengine and internal/beamcli wiring: does every Post seam in D1's list hand its line to the module, with ErrNoOrchStrand preserved on the Orch and RunNotices.Post seams, and does a [dobby chase] line for a forwarded question add no item? Does the level get read per item?"
  - "internal/orchcli, burlercli, loomcli, webstercli, reedcli, adoptcli, beamcli: does every notice path for a run set PostTags.Run, including NotifyAsker, NotifyFrom and beamcli's two empty-tag NotifyRunFrom sites?"
  - "Tests against the acceptance criteria: orchroute at tier1, autonomyengine at tier0 per the amendment, dobbyengine and beamcli as the Added entries place them. Apply the rubric's test economy rules to the new test files."
  - "Repo rules: PATTERN-autonomy-table, PATTERN-lym-files, PATTERN-tolerant-records, PATTERN-hub-events and PATTERN-stencil-ownership. Does the diff land the PATTERN changes the constraints declare, and do any docs or commit messages name the tooling?"
---

Focus set from the decision record's D1 to D4, its acceptance criteria and the diff stat over the review range.
