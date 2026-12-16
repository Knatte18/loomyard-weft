---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/area-trial-lyt-steps-4-7.md:12
    summary: The diff acts on the study's finding of a config write blocked on the push lock, but leaves the study's preamble outcome and its index entry unchanged, against PATTERN-research-preamble.
    fix: "In docs/research/area-trial-lyt-steps-4-7.md, extend the yaml preamble's outcome (lines 6-12) with one clause before its closing \"nothing has yet acted on the other findings.\", such as \"a hub-wide config write commits and leaves the push to the board's background pusher, so it no longer waits on the records push lock;\". Add the same clause in the same place to the study's index entry in docs/research/README.md (lines 378-383). Keep status: open in both, since other findings of the study are still unacted on, and leave the rest of the report as it is."
  - id: F2
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/configcli/configcli_integration_test.go:905
    summary: assertBoardCommitUnpushed returns early and checks nothing when the Bolt checkout has no upstream, so a fixture change that drops the upstream turns both new assertions into silent no-ops.
    fix: "In assertBoardCommitUnpushed, replace the early return when `git rev-parse --verify --quiet @{u}` fails with t.Fatalf naming the Bolt checkout and that it has no upstream, and drop the doc comment's last sentence (\"A Bolt checkout with no upstream holds nothing of origin's, and passes.\"). Unverified: that the hubforge.CopyHub Bolt checkout's branch has an upstream set; hubforge clones from a bare origin, but the branch's tracking config was not read. If it has none, keep the early return instead and leave this finding as accepted."
---

### [BLOCKING] The study the change acts on keeps its old outcome

**Location:** `docs/research/area-trial-lyt-steps-4-7.md:12`

**Issue:** The board entry names this study, and its finding at line 144 reads "A config write in `lyt` blocked for about ten minutes on the records push lock".
The diff fixes that finding, yet the preamble's `outcome` still ends "nothing has yet acted on the other findings.", and the index entry at `docs/research/README.md:383` says the same.
`PATTERN-research-preamble` says: "A change that acts on a study, declines it or replaces it updates the report's preamble and its index entry in the same change".
Earlier fixes from this study, such as the tenter start check and the creel sender judgement, each added their clause to both places.
The diff stat lists no file under `docs/research/`.

### [NIT] The new unpushed assertion passes silently without an upstream

**Location:** `internal/configcli/configcli_integration_test.go:905`

**Issue:** `assertBoardCommitUnpushed` returns at line 906 when `@{u}` does not resolve, and its doc comment at line 901 states that it passes in that case.
The two new calls, at lines 427 and 637, are what pins that the write no longer pushes inline.
If the fixture's Bolt checkout ever loses its upstream, both checks pass without checking anything, and the regression they guard against goes unseen.

## Rejected

- Focus 1 and 2, lock scope and a pusher racing a config write: no defect. `CommitWritten` holds the board write lock through write and commit and releases it before `startBoardPusher` runs. The pusher takes the push lock and then the board write lock, so a commit and a replay never overlap. The write no longer waits on any push lock or host wait. This removes the block the goal describes.
- Focus 3, the preset code and test removal: no defect. The `PushFailedError` branch and its test row could only run on a push error, and the commit seam can no longer return one. The remaining `TestApplyPreset` rows still check what its doc comment states.
- Focus 4, whether the test reaches the changed path: no defect. With `FABRIC_SKIP_PUSH` set to `""`, the old code pushed inline in both steps and moved `@{u}` onto the commit, so `assertBoardCommitUnpushed` fails on the old code. A test that makes a pusher hold the lock through a network failure is not needed to pin that the write never pushes.
- Focus 6, a missed config-write entry point: none. Every hub-wide write (`setHubWide`, `editHubWide`, `menu`, `applyPreset`) reaches `newHubCommit` through `resolveReal`, the reconcile apply is changed separately, and a per-worktree write runs `lym fabric sync`, which already commits and starts a detached pusher.
- Merge danger `two-way` / blast radius `config`: holds. The diff changes no record format and no setting's meaning, and deletes no data. It drops one push, which the board pusher now makes, and the preset answer's `notice` field, which no doc, stencil or Go code reads.
