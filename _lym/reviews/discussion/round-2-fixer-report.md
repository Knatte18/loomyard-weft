---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Round 2 fixer-report — discussion

## Changes

All changes are in `_lym/discussion/decision-record.md`.

- **F1 (fixed, option b):**
  - D6 gains a bullet: `scanThreads` reads only threads within `threadRetention`.
  - `readThread` therefore also takes a dobby reminder line as a parent, either the knock-off reminder or the wait reminder (`waitreminder.go:222,247`), and quotes that line first.
    The knock-off reminder names the slug and key; the wait reminder names the slug and row.
  - The two lines' format moves into one exported formatter and parser in `internal/slackengine`, which `internal/dobbyengine` already imports (`knockoff.go:29`).
  - D6 states that a reply under a post older than the window is not read, and that the operator answers under the latest reminder or top-level naming the slug.
  - D6's Bound now covers a reminder parent's one line.
  - The D6 acceptance criterion gains both reminder-line replies.
  - Scope, D4 and Auto-mode assumptions gain matching lines.
- **F2 (fixed):**
  - D5's pending answer skips a `read` whose subject opens with `[slack relay]`.
    slackengine exports that prefix as `slackengine.RelayNoticePrefix` (new).
  - The `Unverified` LogFilter sentence is replaced with the researched query over `LogFilter{From, To, Since}`, keeping `read` events.
  - The delivery paths gain creel's Stop claim (`hookread.go:155`), and D5 states that the Slack turn hook runs before creel's Stop delivery in `creelStopHookCommand`.
  - The interrupt claim now rests on Claude Code's hooks reference for the Stop event, in paraphrase.
  - The Bound says a reply follows only a forwarded operator message, never a relay notice.
  - The D5 acceptance criterion gains a turn that ends after a notice and posts nothing.
- **F3 (fixed):** D8 says `configChangeNotice` leaves out a beam key equal to the new constant, or one that opens with it and a dot.
  It gives the reason: `ChangedKeys` reports leaf keys, and the exact `unnamedBeamKeys` match covers only scalar keys.
- **F4 (fixed):** D7 says a row whose text also binds the orch's own steps through role text is `text`, even when Go acts on its `lym` cells.
  It names `slack-operator-only` as such a row, with `contracts/orchrole/orch-role.md` as its file, and says its `lym` cells are still asked of `Decide` (`wiring.go:154-155`).
- **F5 (fixed):** D8's `Unverified … Plan confirms it` sentence is replaced with the `env.vars` precedent (`internal/envconfig/template.yaml:5`, `config.go:51-52`).
  The `Unverified here` line is kept as the review proposed.

## Self-check

- fix-way-forward, LOW: no reminder line is guaranteed inside the window, and the operator is not told that an old thread reply goes unread.
  Merged with fix-proposal's LOW.
  Fixed: D6 now says nothing tells the operator.
  It says a reminder inside the window exists only while the presence is slack and `slack.remind_after_min` is under 1440 minutes, which config does not bound.
  It says a top-level message naming the slug always reaches the orch.
- fix-proposal, LOW: under a `remind_after_min` of 1440 or more, reminder threads leave gaps in which no reply is read.
  Merged into the line above; fixed the same way.
- fix-consistency, out-of-scope note (no severity): D5's list of notice sites missed `bridgein.go:871`.
  Fixed: D5 no longer lists every site.
  It names one, and states that every relay mail on that mailbox opens with the prefix except the operator's forward, which fix-proposal confirmed.
- fix-claims: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
