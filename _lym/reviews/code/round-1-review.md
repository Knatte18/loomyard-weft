---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/heddleengine/orchprompt.go#orchPromptText
    summary: The board entry asks for the orch's whole system prompt as an orch session gets it, but ORCH.md shows only the orch-prompt entries; entries aimed at claude-prompt or agents-prompt also reach an orch session and are only pointed to via HEDDLE.md.
    fix: "Two choices for the run's parent. (a) Accept the gap: the entry's second bullet lists what the file holds (the role, the glossary and every orch-prompt entry), and the intro already names the rest; leave the code as it is. (b) Build it: in orchPromptText, also list every entry that reaches an orch session of the hub's orch engine, the targets heddleengine's promptTargetsFor(engine, agentname.RoleOrch) returns, in Layers.Ordered order, and drop the intro line that sends the reader to HEDDLE.md for them. Unverified: how RenderOrchPrompt would learn the hub's orch engine, since it takes only boltDir."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/heddleengine/replayer_test.go:79
    summary: No test catches a break in Replayer.Claims taking ORCH.md; a dropped claim turns a Bolt commit carrying ORCH.md into a plain cherry-pick that can conflict between machines and stall the Bolt replay.
    fix: "In TestReplayer's NameAndClaims subtest, add !r.Claims(\"ORCH.md\") to the failing condition, written as OrchPromptFileName, and r.Claims(\"sub/ORCH.md\") to the must-not-claim side; update the t.Error text to name ORCH.md. Leave the subtest parallel. Do not install an orch role reader in this package's parallel tests: InstallOrchRoleReader sets a process-wide reader, which would break TestRenderOrchPrompt's no-reader assertion and every parallel replayer subtest's Empty result. Unverified: that the extended assertion fails once ORCH.md is dropped from Claims."
  - id: F3
    severity: LOW
    class: design
    origin: handler
    location: internal/heddleengine/orchprompt_test.go:183
    summary: TestRenderOrchPrompt pins static wording of ORCH.md, a file only a person reads (its Orch prompt title and the role section's shipped-with-lym sentence), against the test-economy rule on static prose.
    fix: "In TestRenderOrchPrompt, drop the strings.HasPrefix check for \"# Orch prompt\\n\" at line 183, and in the ordered list shorten the fourth item to start at the fence, \"````markdown\\n# Hub orchestrator\\n\\nUse ```go fences.\\n````\\n\", so it no longer holds the section's heading or sentence. Keep the items that pin the data: the entries under slug and source, their order, the widened fence and the escaped pipe. Unverified: that the shortened item still fails when the role is placed before the entries."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/heddlecli/verbs.go:665
    summary: saveLocked's doc comment says the Bolt write lock covers the overview it renders, but the function now renders ORCH.md under that lock too.
    fix: "Change the second line of saveLocked's doc comment at internal/heddlecli/verbs.go:665 to: // A file in the Bolt checkout is written under the Bolt write lock, which also covers the overview and the orch prompt file it renders."
---

The diff adds `ORCH.md` beside `HEDDLE.md`.
`heddleengine` renders it from an orch role reader installed by `cmd/lym`, at the heddle write, the Bolt replay and the hub reconcile walk.
The code is correct on every path the correctness lens traced, and every changed doc and help text is updated except one comment (F4).
No finding blocks.

### [MEDIUM] ORCH.md shows only the orch-prompt part of the orch's system prompt

**Location:** `internal/heddleengine/orchprompt.go#orchPromptText`

**Issue:** The entry's first bullet asks for "the orch's whole system prompt, as an orch session of the hub would get it".
Its second bullet lists the role, the glossary and every `orch-prompt` entry.
`promptTargetsFor` (`internal/heddleengine/target.go:184`) also gives an orch session the `claude-prompt` and `agents-prompt` targets, and the file leaves those entries out.
Its intro names them and points the reader to `HEDDLE.md` instead.
The change description calls this "as the change asked".
The entry supports either reading, so the call belongs to the parent.

### [MEDIUM] No test pins the replayer's claim on ORCH.md

**Location:** `internal/heddleengine/replayer_test.go:79`

**Issue:** `NameAndClaims` asserts the claims on `heddle.json` and `HEDDLE.md` only.
Without the claim, fabric replays a commit touching `ORCH.md` as a plain cherry-pick.
Two machines on different builds render different role text, so that cherry-pick can conflict and stall the Bolt replay.
The render-after-replay branch never runs under test because no reader is installed.
A test that installs the reader process-wide would break the package's parallel tests, so the fix only extends the claims assertion.

### [LOW] TestRenderOrchPrompt pins ORCH.md's static wording

**Location:** `internal/heddleengine/orchprompt_test.go:183`

**Issue:** `ORCH.md` is read only by people, and nothing in code reads it back.
The test pins the file's title and the role section's sentence, which a rewording would break without any behaviour changing.
The other assertions pin data (entries, order, fence width, escaping) and stay.

### [LOW] saveLocked's doc comment still names only the overview

**Location:** `internal/heddlecli/verbs.go:665`

**Issue:** The comment says the lock "also covers the overview it renders".
The function now renders `ORCH.md` under the same lock (`verbs.go:690`).

## Focus verdicts

- **Section order:** not a defect.
  An orch session gets its system prompt at launch and reads the role when its first message points to it.
  Shuttle appends the passages at launch, and the orch start pointer names the role path.
  Entries, then role, then side files is therefore the order the orch gets them.
- **Bolt sync commit:** not a defect.
  The Bolt commit stages the whole checkout (`commitWeftAt` → `StageAllAndCommit`, `internal/fabricengine/recordsgit.go:260`), and no staged-file list names `HEDDLE.md`.
  The reconcile walk adds `ORCH.md` to `written` when it changes.
- **Failure paths:** not a defect.
  The role render's only new failure is a fill error of the role embedded in the binary.
  That error is the same on every run of a build, and `TestHubRole_ListsEverySideFileWithItsEvent` catches it before release.
  A replay abort from it behaves as a `RenderOverview` failure already did.
  `one-way` and `heddle` cover the change.
- **Reader install coverage:** not a defect.
  `InstallOrchRoleReader` sits under the same pre-run guard as `RegisterBoltReplayer(heddleengine.Replayer{})`.
  Every process that registers the claim therefore also has the reader, and the board pusher and the reconcile walk run through that pre-run.
- **`listedSideFiles`:** not a defect.
  All 13 `role-*.md` bullets in `contracts/orchrole/orch-role.md` open with a code span and a colon.
  The two continuation lines join, and the unpointed bullet is skipped.
  The test checks every `OnDemand` file once.
- **`roleValues` refactor:** not a defect.
  Its values match the old inline map for every request set, the unpointed condition included.
  `TestRenderRoleFile_RendersWhatTheWorktreeHasActive`'s rows still pin it.
- **Header wording and allowlist:** not a defect.
  The intro names `lym heddle set` (and the override layer) for entries and a task on lym for the role.
  Both allowlist keys name real declarations holding "system prompt".
- **Test economy:** F2 and F3.
  The two new tests do not overlap existing tests.
  The reconcile walk's `ORCH.md` snapshot and restore has no test, but `ORCH.md` is derived and the next render rebuilds it, so a break loses no data.

## Rejected

- Reconcile walk's `ORCH.md` snapshot and restore untested: the file is derived and re-rendered at the next heddle write or walk, so a break corrupts no record.
