---
round: 1
focus:
  - "Search the repository outside the diff (orch role files under contracts/orchrole, stencils, docs, specs, Go doc comments and message strings) for statements about who makes, promotes or releases a task under full autonomy: does each still agree with the new rule, or should it have changed in this diff?"
  - "Read contracts/orchrole/role-autonomy.md whole: do the Full autonomy opening, Triage of bug notes, Releasing every other note, the Sketch rules and the severe classes agree on which entries the orch may merge, promote and release, and in particular on where bug notes, research notes, motif work and projects fall?"
  - "Compare what Releasing every other note leaves unreleased with the board entry under Goal: is each exclusion licensed by it, and is any note or draft task the entry wants released left with no path to release?"
  - "Check each verb, field and board behaviour the new section relies on (lym board list, get, merge, upsert, promote and release, parent_beam, outsider_text, module labels, depends_on, why, profiles, project release) against the code: can the orch carry out each step as written, in the order written?"
  - "Check the new section's safety conditions against the existing triage rules and the board's own gates: outside-authored text, entries of other worktrees, drafts held back on purpose or already running, dependency chaining and cycles, and repeated reads of the same board: can any step release or fold something it should not?"
  - "Check the triggers for reading the board: does the orch receive each named line and can it recognise its first turn under full, including when autonomy is switched to full mid-session?"
  - "Check board-policy.md and glossary.md as the diff leaves them, and each claim in _lym/landing/summary.md including Design decisions and Merge danger, against role-autonomy.md and the diff."
---
The diff is prose only, in the orch's autonomy file, the board policy and the glossary.
The weight of the review is on consistency with unchanged text and code, and on whether the new steps are executable.
