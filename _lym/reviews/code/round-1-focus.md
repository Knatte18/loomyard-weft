---
round: 1
focus:
  - "Section order in `internal/heddleengine/orchprompt.go` `orchPromptText`: the board entry lists the role, the glossary and the `orch-prompt` entries 'in the order the orch gets them'. The diff puts the system-prompt entries first, then the role. Settle whether that matches the order an orch session receives them, by reading `internal/orchengine/prompt.go` and the shuttle launch path."
  - "Bolt sync commit: the board entry says Bolt's sync commits ORCH.md as it commits HEDDLE.md. Settle whether the board's detached Bolt sync stages ORCH.md after `lym heddle set`/`remove` and after the reconcile walk's board write. Check for any staged-file list or path allowlist that names HEDDLE.md or heddle.json but not ORCH.md."
  - "Failure paths: `RenderOrchPrompt` errors now fail `saveLocked` after the save, and fail heddle's `Replayer.Apply`, which aborts the whole Bolt replay in `internal/fabricengine/replay.go`. Settle whether a role-reader failure can block unrelated Bolt pushes. If it can, settle whether the change description's `**Blast radius:** heddle` and `one-way` door cover that."
  - "Reader install coverage: `heddleengine.InstallOrchRoleReader` is called once in `cmd/lym/main.go` beside the replayer registration. With no reader installed, `RenderOrchPrompt` writes nothing while `Replayer.Claims` still claims ORCH.md. Settle whether any process that runs a heddle write, a Bolt replay or the reconcile walk lacks the reader, which would drop a commit's ORCH.md or leave it stale."
  - "`orchengine.listedSideFiles` parses side files from role bullets opening with a code-span name and a colon, plus indented continuation lines. Check it against the real `contracts/orchrole/` role text: is every `role-*.md` the role points to listed with its correct, complete event? Does a nested or differently formatted bullet get missed or mis-joined?"
  - "`roleValues` refactor in `internal/orchengine/prompt.go`: confirm `RenderRoleFile` renders byte-identical role files to before for every request set, including the unpointed-marker condition."
  - "Header wording in `orchPromptIntro`: the board entry asks for a header saying how each part is changed (`lym heddle set` for heddle entries, a task on lym for the role). Check the intro and the change description's claims against the rendered text. Check also that the new `contracts/stencils/engineterms_test.go` allowlist keys match real declarations."
  - "Test economy: check whether `TestRenderOrchPrompt` and `TestHubRole_ListsEverySideFileWithItsEvent` overlap existing heddleengine or orchengine tests. Check whether the new reconcile-walk path (`renderHeddleFiles`, the snapshot and restore of ORCH.md) and the replayer's ORCH.md handling, which could corrupt a Bolt record, have a test that would catch their break."
---

The diff adds ORCH.md, rendered by heddleengine from an installed orch-role reader, at the heddle write, Bolt replay and hub reconcile points.
The board entry's own order wording and its Bolt-sync clause are the scope questions most likely to diverge.
The replay error path and the side-file parser are the correctness risks.
