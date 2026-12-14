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
    disposition: fixed-differently
    reason: "Card 5 is changed as proposed, but card 7's readiness check is not left unchanged: a hand that reaches no server is now retried within the bound, because an open that spawns nothing can still read the previous server's record between the lock and the bind."
  - id: F6
    disposition: fixed-differently
    reason: "The defaults are listed as three entries, without the proposal's trailing no-swap entry: htmx 2.0.4's source has only 204, [23].. and [45].. (dist/htmx.js lines 264-268)."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

# Plan fix, round 1

`lym loom validate-plan` answered `ok` after the review's fixes, with informational findings only.

## Changes

- F1, card 3: each filter link is an `hx-get` of the page URL with `hx-target="body"` and `hx-push-url="true"`, and the subtest asserts the three values. Card 4: `TestServer` asserts the tile's `hx-get` keeps `hubs=unreadable`.
- F1, card 4: the frame's links and scripts are in `<head>`, since htmx runs the scripts of a body it swaps in.
- F2, card 3: `PanelRequest` gains `Layout`, and `Query` excludes the panel route's parameters. Card 4: the panel route takes `l`, `w` and `h`.
- F3, card 4: one shortname lookup answers 404, 409 and 422 on every `/h/<shortname>...` route.
- F4, card 4: `NewServer` sets the last authorized request to `Now()`. Card 5: the idle row's clock starts at the server's build.
- F5, card 5: `Run` writes the state record once, after the bind. Card 7: a hand that reaches no server is retried within the bound.
- F6, card 4: the `responseHandling` order is stated, and `TestServer` asserts the first match for 409 and 422.
- F7, card 4: `view.js` hides `#gone` again on a successful `htmx:afterRequest`, and listens on `document`.
- F8, card 5: the `beforeExec`-only row is gone, and the `KeepIdentity` follow-up runs from the `failed` row.
- F9, card 7: `cmd/lym#newRoot` is under **Edit:** and adds `view` to `root.Long`.
- F10, card 6: D's Bolt record is written before D is recorded as `one`, and the stale entry is recorded last.
- F11, card 5: `Run` and `watchServer` are in `internal/hubview/run.go`, which `unboundedWaitFiles` gains.

## htmx facts the review left unverified

Read in `htmx.js` 2.0.4 from unpkg:

- A full-document answer into a `body` target swaps the body's content and processes the new elements.
- `resolveResponseHandling` returns the first entry whose `code` pattern matches (lines 4639-4655).
- `handleAjaxResponse` sets `detail.successful` (lines 4782-4783).

## Self-check

- fix-consistency: no findings.
- fix-claims: no findings. Its note that two htmx facts rested on a summary is closed by the source lines above.
- fix-proposal: LOW, F5 leaves the no-spawn path reading the previous record: fixed (card 7).
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
