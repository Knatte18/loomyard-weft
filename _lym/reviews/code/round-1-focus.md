---
round: 1
focus:
  - "internal/boardengine/raddlefile.go (FileRaddle with ReleaseParts, ReleaseRaddleParts) and board.go (raddleFiled): does releasing inside these writes apply every rule, stamp and refusal that a release through the set-status path applies, including for parts with depends_on, parts in a grouping project, and the park test on a part versus its project?"
  - "internal/loomshed/raddlefile.go, steps 3 to 6 and their retries: across a halt and resume at each step (beam creation, release, notice, entry end, a failed store write, a done marker already present, a changed proposal hash), is every filed task released when it should be and not before, and what happens to a task someone set back to draft or parked between attempts?"
  - "The beam shape between the filing write and ReleaseRaddleParts: can anything act on the draft parts in that window, such as the autonomy module's draft offer (internal/autonomyengine/release.go)? Settle this against the record's line that no draft offer is forwarded for a task raddle filed, and settle the same line for a part left draft under a park that is later lifted."
  - "Tasks now start without a manual release: in internal/loomcli/raddlewiring.go (File and its steps-warning notices) and the order of writes in FileRaddle, can a parent's dobby start a filed task before something it relies on is in place (warning delivered, raddle store written, dependencies repointed from the run's entry)?"
  - "Statements outside the diff's edits that rest on filed tasks being drafts: check contracts/stencils/raddle/, contracts/specs/raddle-proposal-spec.md, docs/, plugins/ly/skills/board/SKILL.md, CLI help text and Go comments against the record's last change bullet. For the stencil's 'every open task another raddle run filed', does `lym board raddle <slug>` print that set?"
  - "The wording on parked tasks and beams in raddleFiledNotice, raddleModeRules and its doc comment (internal/loomengine/raddletable.go), the package docs and the glossary: does each match what the code does for the beam shape and for a part under a park, and does a test check each changed behaviour it names?"
---

Seed focus for round 1, drawn from the decision record and the single commit in the review range.
The entries are places to look, and no finding has been confirmed.
