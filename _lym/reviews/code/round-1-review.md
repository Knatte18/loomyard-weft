---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    location: internal/boardengine/verbfamilies_test.go#TestPromoteVerbs
    summary: "The deleted promote refusal of an unknown dependency has no holder: the rule map names TestValidateDependencyGraph, which drives upsert, and no kept test promotes with a dangling depends_on."
    fix: "Add one store row to TestPromoteVerbs, built on the `seeded` helper: call `s.PromoteWithDeps(\"a\", []string{\"ghost\"})`, require an error containing `dangling dependency`, and require that `s.GetTask(\"a\")` is still a note with no depends_on. Unverified: that the row fails once `promoteTo` stops calling `validateWrite`."
    origin: handler
  - id: F2
    severity: LOW
    class: scope
    location: internal/creelcli/cli_test.go#TestCreelCLI
    summary: "The deleted subtest `log --id prints a carried entry's kind` was the only check that `lym creel log` prints a `kind` key; its named holder, TestDaemon_Lifecycle, asserts the engine's entry field, not the CLI output."
    fix: "In an existing TestCreelCLI subtest that reads `creel log` entries of a posted message, such as the `post --expect-reply` one, assert that the posted entry's `kind` field is `mail`. Unverified: that the assertion fails once the `kind` key is dropped from the log entry map in internal/creelcli/verbs.go."
    origin: handler
  - id: F3
    severity: LOW
    class: scope
    location: internal/boardengine/broadrig_test.go#refOf
    summary: The new rig declares `refOf` and `boardEntryAt`, which nothing calls.
    fix: Delete `refOf` and `boardEntryAt` from internal/boardengine/broadrig_test.go, and drop the words about refs and board entries from that file's header comment.
    origin: handler
  - id: F4
    severity: LOW
    class: scope
    location: internal/boardengine/rename_test.go#newRenameBoard
    summary: "D4 and card 8 step 3 replace the per-concept temp-dir board builders with one builder in the rig, but newRenameBoard still builds its own Config and the shared newProjectBoard stays in project_test.go."
    fix: "In newRenameBoard, replace the `t.TempDir` and `boardengine.New(boardengine.Config{...})` lines with `b, boardPath := newTestBoard(t, func(cfg *boardengine.Config) { cfg.Clock = func() time.Time { return *now } })`. Move newProjectBoard unchanged from internal/boardengine/project_test.go into internal/boardengine/broadrig_test.go; both files are package boardengine_test."
    origin: lens:code-scope
  - id: F5
    severity: LOW
    class: scope
    location: internal/boardcli/intake_test.go#newIntakeBoard
    summary: "D4 asks for one shared rig file per package, and boardcli's intake flow still takes its builders from two test files."
    fix: "Create internal/boardcli/rig_test.go in package boardcli, holding support only with no test function, and move the intake builders newIntakeBoard, newIntakeStrand, newStrandBoard and the shuttle builder they use into it unchanged. The file stays internal, since TestIntakeFlow calls unexported intake functions."
    origin: lens:code-scope
  - id: F6
    severity: LOW
    class: consistency
    location: docs/research/no-fake-other-modules/mail-board.md:105
    summary: The stand-in inventory still places the slackengine fakes this diff moved into rig_test.go in their old test files.
    fix: "In the file column of docs/research/no-fake-other-modules/mail-board.md, name `rig_test.go` for fakeSlack, fakeMailbox, readStep, fakeHub (lines 105, 108, 109), for fakeDialer, fakeSocket and fakeLive (lines 107, 110, keeping the other files listed there), and for the hand-built `Geometry` in place of `inbound_test.go` (line 112). On line 12, add `rig_test.go` to the creelengine users of `Hubs`."
    origin: lens:code-affected-set
---

The moved production rules keep their behaviour.
Read order, refusal words, precedence and the lock around each judgement are unchanged in the files the focus lists.
The skip-variable rows sit where D3 puts them, the PATTERN holders D9 lists exist, and the `verbs.go` ratchet equals its line count.
The boardengine tier1 git-call rise has a recorded baseline raise.

The findings are in the test cut: one guard against a dangling dependency lost its holder, and the rest are smaller gaps.

I did not run tests or the builder-cap checks.
I counted the builder call sites by grep, and the counts match the three caps.

### [MEDIUM] Promote with an unknown dependency has no holder

**Location:** `internal/boardengine/verbfamilies_test.go`, `TestPromoteVerbs`
**Issue:** The cut removed the `unknown dependency` row of `stepPromote_Refusals`.
The rule map names `TestValidateDependencyGraph`, which only upserts.
The promote rows in `TestPromoteVerbs` and in `verbs_test.go` pass only known dependencies or malformed values.
`promoteTo` validates through its own `validateWrite` call, and a lost call would store a dangling `depends_on`.
D6 keeps a row for a case that guards a corrupt record.

### [LOW] The printed `kind` of a log entry has no holder

**Location:** `internal/creelcli/cli_test.go`, `TestCreelCLI`
**Issue:** The deleted subtest asserted the `kind` key of `creel log --id` output.
The named holder reads `entry.Kind` through the Go client, and a grep of creelcli's tests finds no other assertion of the printed key.

### [LOW] Two rig helpers are dead

**Location:** `internal/boardengine/broadrig_test.go`, `refOf` and `boardEntryAt`
**Issue:** Neither has a caller in the package.
D6 deletes helpers nothing uses.

### [LOW] Board builders only partly merged

**Location:** `internal/boardengine/rename_test.go`, `newRenameBoard`; `internal/boardengine/project_test.go`, `newProjectBoard`
**Issue:** `newRenameBoard` differs from `newTestBoard` only by a clock, yet builds its own board.
`newProjectBoard` serves builders in other files and sits outside the rig.

### [LOW] boardcli has no rig file

**Location:** `internal/boardcli/intake_test.go`, `newIntakeBoard`
**Issue:** The plan carries no boardcli rig card, so the intake builders stayed where they were.

### [LOW] Stand-in inventory points at the old files

**Location:** `docs/research/no-fake-other-modules/mail-board.md`
**Issue:** `PATTERN-test-stand-ins` points to this inventory, and a sweep task reading it would look in the wrong files.

## Rejected

- slackengine per-loop harnesses still in their loop files (lens code-scope): they already build over the rig's `harness` and stand-ins, which is what card 23 asks.
- The rule map groups the reconcile subtests instead of naming each: every subtest is kept unchanged in the flow, and the map lives in commit messages that a fixer cannot change.
- The cut Stop-hook subtest leaves `stop_hook_active` unwired in tests: by reading, the deleted test would also pass with the flag dropped, and the echo subtest still sends a Stop event through the CLI.
- creelengine and slackengine test lines rose: the record sets no percentage, the growth comes with the rule tables and rig moves the plan orders, and I did not identify further deletable cases that would reverse it.
- boardengine tier1 git calls rose: D8 asks for the figure, which is stated, and the baseline raise gives the reason.
