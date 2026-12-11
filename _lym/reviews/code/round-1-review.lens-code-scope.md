```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the decision record, and each goal point back to the changes that build it.

**Decisions.** The answer key is the decision record alone. Its `## Goal` has five points and the record has no `Added after Discussion` entries.
- G1: Raddle files each task released, in proposal order, with the proposal's `depends_on`, so the parent's dobby starts each task once the tasks it depends on have landed.
- G2: The proposal's approval stays as it is, and nothing is filed before it.
- G3: The closing line names the filed tasks as released.
- G4: No draft offer is forwarded for a task raddle filed.
- G5: The raddle stencil, `docs/` and the board skill drop every statement that raddle's tasks wait as drafts.

**Per change**
- C1, the filing write releases the parts (`RaddleFiling.ReleaseParts`, `raddleFiled`, `unparkedParts`, and the `raddleFiled` branch in `boardCriticalSectionRollingBack`): traces to G1.
- C2, the beam shape releases after the beam exists (`Board.ReleaseRaddleParts`, the loomshed `ReleaseParts` seam and its call in `finish`, the loomcli wiring, and `ReleaseParts: proposal.Shape != ShapeBeam` in `filing`): traces to G1 for the beam shape. Holding the parts draft until the beam exists is a means of carrying out G1, not new scope.
- C3, the `raddleFiledNotice` text: traces to G3.
- C4, the `raddlePresentRules` text and the `raddleModeRules` doc: forced by C1 and C2, because the old text told the operator that tasks land as drafts. It also falls under the spirit of G5.
- C5, the stencil changes "draft task" to "open task": traces to G5.
- C6, the two `draft` rows in the glossary: traces to G5 (`docs/`).
- C7, the doc comments (`boardengine/doc.go`, the `raddlefile.go` header and the `FileRaddle` doc, the `board.go` critical-section doc, `loomshed/doc.go`, the `Call` and `finish` docs, the `raddlewiring.go` comment): forced by C1 and C2, whose old text had gone stale.
- C8, the test changes in `boardengine/raddlefile_test.go` and `loomshed/raddlefile_test.go`: forced by C1 to C3.
- None of the changes traces to no decision.

**Per decision**
- G1: built by C1 and C2, except for a part under a park, which the diff files draft. See F1.
- G2: needs no change. The diff leaves `verify`, the approval match and the filing order in `Call` untouched.
- G3: built by C3.
- G4: no change builds it directly. It holds only as far as no raddle-filed task is draft, and two cases leave raddle-filed tasks draft. See F1 and F2.
- G5: built by C5 and C6, with C4 as well. The board skill holds no raddle-draft statement: the `SKILL.md:56` line is generic. A grep of `docs/` found no other raddle-draft statement.

**Findings**

F1. Severity MEDIUM, class `decision`.
- Location: `internal/boardengine/raddlefile.go:155` and `:224-234` (`unparkedParts`), and `internal/loomshed/raddlefile.go:128-129`.
- Summary: the diff files a part that stands under a park as draft. That contradicts G1 ("Raddle files each task released") and G4 ("No draft offer is forwarded for a task raddle filed"). Once the park is lifted, the part is an ordinary draft, and `planOffers` offers it.
- Evidence:
  - `checkParkedReleases` refuses the release of a task under a park (`park.go:96-118`).
  - `planOffers` offers every unparked draft task (`autonomyengine/release.go:69-103`).
  - The change description admits the gap under Design decisions: "This is the one case where a raddle-filed task can still reach a draft offer".
  - The record's `## Rulings` section is empty, so no ruling accepts this departure.
- Fix: leave the code in place and defer the finding to the run's parent. The parent either rules that a parked part stays draft, or asks for a guard so that no draft offer goes out for a raddle-filed task, for example `planOffers` skipping slugs the raddle store lists as filed. The parent files that guard as a board note if it falls outside this task.

F2. Severity MEDIUM, class `scope`.
- Location: `internal/loomshed/raddlefile.go:400-410` (`finish`, beam branch) and `:443` (`ReleaseParts: proposal.Shape != raddleparser.ShapeBeam`).
- Summary: G4 is not built for the beam shape. Its parts are filed draft, and they stay draft whenever `CreateBeam` or `ReleaseParts` halts the row, until a resume. During that halt the autonomy module offers them as drafts once its quiet window has passed, and an orch release then starts them under the parent before the beam exists.
- Evidence:
  - `finish` returns `p.halt` on either failure, with the parts still draft (`raddlefile.go:401-410`).
  - `offerDrafts` mails a due offer after `offerQuietWindow` (10 minutes) when the row gives the orch the release (`autonomyengine/release.go:27,180-200`).
  - `planOffers` offers a task in a project that is not yet a beam only through its project. The new beam project carries no status, so it qualifies (`release.go:85-103`).
- Fix: make sure no draft offer reaches a raddle-filed beam part while the row is halted. For example, have the autonomy module skip draft tasks the raddle store records as filed. Alternatively, stamp the beam's parts so that `planOffers` skips them until `ReleaseRaddleParts` runs. Either way, keep the release after the beam exists.

I made no tool calls and created no throwaway repositories.
