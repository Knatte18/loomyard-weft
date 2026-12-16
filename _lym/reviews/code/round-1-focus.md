---
round: 1
focus:
  - "Readers of PATTERN against the two-form rule: trace every caller of `pattern.ReadOverview`, `ReadRules`, `EntryBullet` and the other overview, entry-id and background readers (prompt injection, raddle context, plan checks, plan and code review gates, patternlint, bouncer, webster) and settle for each whether it has to see local entries and their backgrounds when both forms or only `PATTERN.local.md` exist."
  - "Landing write (`internal/loomcli/localpattern.go`, `internal/heddleengine/patterntarget.go` `ApplyPatternChanges`, `internal/landingshed/finalize*.go`): check which declared entries reach the store when an ID is held by the committed form, the local form, both or neither, against what the specs and stencils in the diff say a local entry is. Check too that a retried or resumed Finalize, a landing that skips this producer, and the point where the decision record is read neither lose nor wrongly repeat a change."
  - "Declared text to stored rule: follow the `adds` and `changes` text from `discussionparser.ParsePatternChanges` through `LocalEntry.WithRule`, and check that the stored entry line is well formed and that entry-shape and size limits hold on every store write path (`set`, `import-pattern`, landing apply), including the layered render."
  - "Plan gate relaxation (`internal/loomshed/patternplan.go`, `loom-rubric-plan-review.md`, the pattern directive stencils): settle whether the gate, the landing write and the prompts use the same definition of a local entry, so that no declared change is left with neither a card nor a store write."
  - "Parse, import and render round trip (`internal/pattern/local.go`): check `CommittedEntries` and `RenderLocal`/`ReadLocalOverview` against loomyard's own `PATTERN.md` and `pattern/` files (wrapped entry lines, topics, background headings and links, prose outside entry lines) and against the anchor versus worktree-root lookup order the decision record names."
  - "`PATTERN.local.md` as a heddle rendered file: check that it is excluded from git, rendered and removed in every place heddle's other rendered files are, at each worktree's anchor, so it cannot be committed or left stale."
---

The answer key is the decision record's Goal only: its Scope, Decisions and Acceptance criteria are empty and it was written with no interview.
The open questions it lists (storage shape, precedence, the add-entry route) were therefore settled in the diff itself, and that is where review attention is most useful.
