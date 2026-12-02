---
verdict: APPROVED
prior:
  - id: F1
    status: open
    answer: "Board.View at internal/boardengine/board.go:428 still passes nil to buildView, so the page lym board open serves live shows each entry's own account field. The parent ruled it in scope, so it is carried as design work."
  - id: F2
    status: resolved
    answer: "unregisteredRefusal now names pinning another letter, the entry's account through lym board upsert and beam.task_account, and keeps set auto only as the way off a pinned letter. A letter pin goes through settleRow(rowPin) and never resolves the chain, so that way forward succeeds."
  - id: F3
    status: resolved
    answer: "The notice now says the change reaches the pair at its next Claude launch and a pin holds until set auto. That matches decideRow at rowAtLaunch: an unpinned row resolves the chain afresh, and a pinned row passes its pin."
  - id: F4
    status: resolved
    answer: "TestEngineWorktree now calls Account(\"B\") on every row. The task row must answer B from the pin place, and the prime and beam rows must answer their own account, so breaking the task's pin wiring fails the test."
  - id: F5
    status: resolved
    answer: "ShowAccounts labels a task's line account on both the success and failure paths, the test expects account 1, set in the pin, and the claudecli group help and show help name the account setting and its place."
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
findings:
  - id: F1
    carries: F1
    severity: MEDIUM
    class: design
    location: internal/boardengine/board.go:428
    summary: The board.html page that lym board open serves live shows each entry's own account field, not the resolved setting or auto → B that D14 asks of board.html; only the rendered board-data.js carries the resolved cell.
    fix: "In Board.View (internal/boardengine/board.go:423-429), read the modes the way the render does and pass them to buildView instead of nil. Build them with readBeamModes(b.boardPath, store.Tasks(), b.out), which render.go:36 already calls in the same package, so ViewEntry.Account carries the resolved cell on the live page too. Then drop the sentence 'The page served live builds the projection with no settings read, so there it is the entry's own account field.' from internal/boardengine/doc.go:176, and drop 'The page `lym board open` serves live shows each entry's own `account` instead.' from docs/reference/claude-accounts.md:163. Unverified: what readBeamModes costs per live request, since its body and the hubgeom reader it installs were not read beyond BeamModes; and whether a test pins View's nil modes."
---

### [MEDIUM] The live board page shows each entry's own account, not the account it uses

**Location:** internal/boardengine/board.go:428

**Issue:** D14 asks that `board.html` show a task's resolved setting and, for a task with a row on the rendering machine, the latest session's letter.
The rendered `board-data.js` does, since `renderFiles` passes the render's modes to `buildView`.
`Board.View`, which backs the page `lym board open` serves live, still passes `nil`, so `accountText` falls back to `t.Account` there.
The parent ruled this in scope, so it is carried as design work rather than a decision.

## Focus answers

- `unregisteredRefusal` and `SetAccount`: for a task worktree, `lym claude account set <letter>` runs `settleRow(rowPin, …)` with a setting that returns the letter, without resolving the chain.
  The next launch passes the pin through `worktreeAccount` into `chain.Pin`, and `lookupAccountWithPlace` answers the pin before it walks any place.
  So that way forward succeeds even under an absent beam.
  Registering the number and remapping the letter both succeed.
  Setting the entry's own account wins over every place but a pin, so it succeeds for an unpinned task.
  Setting `beam.task_account` succeeds only when no nearer place decides.
  When the task's own entry, a plain project's account or a nearer beam's `account` named the refused letter, that way resolves the same chain and is refused again.
  The refusal joins it with "or", and the prior fix text asked for exactly this wording, so I raise no new finding; this round's rule allows only BLOCKING ones.
  `set auto` is offered only as the way off a pinned letter, which is accurate.
- `worktreeAccount` and its test: a task's pin that stopped reaching the chain fails the task row's `Account("B")` assertion.
  A pin given to a beam or the prime would not fail the test, but it would change nothing either: `LookupAccount` sends a non-entry head to `LookupOrchAccount`, which ignores `chain.Pin`.
  The test pins the behaviour that matters, so this is not a defect.
- The board upsert's account notice matches launch-time resolution in `decideRow` and the pin rule.
- Messages and docs naming `beam.account`: `account show`, the claudecli help, the hubgeom, dobbyengine, configreg and runprofile docs now name the key or place that decided.
  Three spots still say `beam.account` where `beam.task_account` or a pin can decide.
  All three sit outside this round's changed hunks or below BLOCKING, so none is raised:
  - `AccountBeamAbsentError.Error` (internal/dobbyengine/tasksetting.go:74) names `beam.account` even for a `beam.task_account` lookup.
  - `worktreeAccount`'s error prefix (internal/hubgeom/engineworktree.go:41) says `read beam.account` for a task whose value came from `task_account`.
  - docs/reference/claude-accounts.md:171 still says `account show` prints the `beam.account` the worktree follows.

## Checks run

- `go build` of claudeengine, hubgeom, boardengine and boardcli: passes.
