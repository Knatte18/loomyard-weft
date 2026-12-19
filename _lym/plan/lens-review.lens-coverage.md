```yaml
lens: coverage
outcome: reported
```

Coverage lens: whether every decision and acceptance criterion in the decision record has a card that carries it and a planned test that reaches it.

**MEDIUM — D3 `internal/boardcli` (intake moves): `intakeImport`'s decisions are not moved, so they get no table rows.**
- D3 names three functions to move: the intake filtering and close decisions inside `strandListing`, `intakeImport` and `intakeClose`.
- Card 12 edits only `internal/boardcli#strandListing` and `internal/boardcli#intakeClose`.
- `intakeImport`'s branches stay inline and get no row in `TestIntakeRules`:
  - the recorded no-op return when `len(result.Recorded) > 0`;
  - the tented "the board is written, but …" refusal;
  - the close-failure short result.
- Card 13's flow reaches them through the verb, but D1/D3 ask for a move and table rows for each D3 family.
- Card 13 also says these rows "keep rows of their own". That is a flow row, not the D1 table D3 asks for.

**MEDIUM — D3 `internal/slackengine` (retry hold): the "hold" half of "the retry cap and hold" is not moved.**
- Card 23 moves only the time window (`failingWindow`), the refusal cap (`refusalDrops`), retention and the deliver drop.
- These decisions stay inline with no table row:
  - `inbound.attempt`'s choice to clear or re-owe a read, and its rate-limit `notBefore = now + RetryAfter` (inbound.go:465-492, also used by `retryOwed` at 328-364);
  - `bridgeSender.hold`'s hold-kind decision (bridgeout.go:397, called at 253/306/330 with `sendHoldKinds` at :46).
- No card lists them, and D8's map would have no family row for them.

**MEDIUM — D3 `internal/creelengine` (mail verb validation): card 17 relocates helpers that are already pure and moves the inline validation of only one verb.**
- `validateBody`, `validateLine` and the other moved helpers are already pure functions. Under D3 they are a fold, not a move.
- The inline validation that D3 names stays where it is:
  - `Store.post`'s order of `refuseOtherHub`, machine and other-hub routing, `validateLine`, `checkLocalSend`, `interruptBeforePost` (verbs.go:170-217);
  - `interruptBeforePost`'s hold and pause refusals (142-168).
- `TestMailRules` reaches none of those refusals.

**MEDIUM — card 17's `checkHoldRequest`: the card leaves the implementer to find out whether the duration check can move.**
- It says the duration check moves after the target read "only if that changes no outcome, and otherwise stays first".
- verbs.go:1250-1255 settles it: the duration check runs before `s.strandTarget(receiver)`. Moving it changes which error an unknown receiver with a bad duration gets, so it must stay first.
- As written, `checkHoldRequest(sender, target, duration)` bundles the duration check with the post-read checks, which contradicts D2's same-order rule.
- The rubric's "research step" applies. The fix is to drop `duration` from `checkHoldRequest`, or to state that the duration check stays in `Store.Hold` ahead of the read.

**LOW — D3 relay give-up: card 24 does not move the give-up exits.**
- Not moved:
  - "no orch's button left on" (`wakeLoop.wake`: `len(remaining) == 0` gives `exiting`, relay.go:696-698);
  - the failed-re-exec retake exit (relay.go:727-730);
  - the missing-token exit (relay.go:207-209).
- Card 24 covers only the lock wait, first-read and channel-ensure. D3's "give-up rule in … `RunRelay`" is partly unplaced, with no row and no map family.

**LOW — card 4: the rows are left for the implementer to find instead of named.**
- For `TestFabricReplay` the card says "a `replayRow` for each by-entry merge outcome … that no row holds yet".
- For `afterOwnerPush` it lists rows ("the last attempt still ahead and refused", "a claim write landing with the pusher started") that are nowhere read against `ownerplan.go:250-272`'s body.
- So which cases cards 6 and 7 drop is not pinned. D6 needs each deleted case's rule sitting in a row first, and card 4 does not show that.

**LOW — D8 delivery: the figures and rule map ride only in card 27's commit message body.**
- D8 and its criterion say "the change description gives" them. The plan does not show that the landing's description reads commit bodies.
- `.scratch/test-cut-figures.md` is task-local and not committed. If a card runs in another session or on another machine without that link, the rule map that cards 5–26 append to is lost.

**LOW — card 1: the card commits no file.**
- Its only target is a git-ignored `.scratch/` file, so its commit is empty. That conflicts with "independently committable".

Tool calls:
1. Grepped `pushLockWait` in boardengine and read verbs.go:1241-1277 (`Store.Hold`). My context lacked whether an external test can shorten `PusherSync`'s wait (it can, through `Config.PushLockWait`) and the order of `Store.Hold`'s checks.
