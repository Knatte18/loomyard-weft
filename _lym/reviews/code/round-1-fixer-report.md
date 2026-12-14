---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "checkHandedHub's refusal is returned unwrapped only when the resolved hub directory holds a Bolt checkout; a plain git worktree resolves its parent as the hub, and keeps the outside-a-hub text"
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "handToServer owns the one spawn site instead of taking a flag from runOpen, and a lock seen held is taken as free only on two polls in a row, since a re-exec frees it for a moment"
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "refusal pages link each other shortname once and without a path, since hubLinks' paths would name other hubs on a conflict page; every refusal of a hub's pages carries the links, not only lookupHub's two"
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F1: `hubview.Origin` and `hubview.HubsPathField` replace the repeated literals in `viewcli`; `WriteLauncher` builds its address from `Origin` too.
  `layoutPageURL` builds the layout URL for `layoutURL` and the hubs panel.
- F2: `validateLayoutName` splits the name checks out of `validateLayout`.
  A layout with a refused name has no tab and its refusal shows on the frame; `/h/<shortname>` skips it.
  `refuseLayout` now names `/h/<shortname>`, so it never names a first layout that cannot be routed.
  Red-checked: `TestServer/RefusedLayoutNamesShowOnThePage` failed with `GET /h/names = 422` and the refusal lines missing.
- F3: `resolveWorkingHub` wraps the outside-a-hub text; "then reload the page" moved to `readHub`.
- F4: the timeout refusal names the log as the place to find why the server ended.
- F5: `handToServer` starts the server when a poll finds the lock free.
  Not tested: no test drives an exiting or re-executing server.
- F6: `viewconfig.Tile.Unknown` collects unknown keys and `validateLayout` refuses them.
  Verified the review's open point: the layer merge, reconcile and prune carry a list whole, so a key inside a tile survives.
  A misspelt required key in the first tile of the first layout is refused earlier, by the config load, as a missing key.
  Red-checked: `TestValidateLayouts/MisspeltKey` failed with `error = nil`.
- F7: red-checked: `TestServer/RefusalLinksTheOtherHubs` failed with the link missing.
- F8: red-checked: `TestServer/LayoutFrame` failed on `"ignoreTitle":false`.
- F9: `resolveHandedHub` returns the path, prime and shortname; `listHubs` builds the hub from them.
- F10: red-checked: `TestValidateLayouts/ColumnAtTheIntegerMaximum` failed with `error = nil`.
- F11: `serveAuth` stamps the request after the token check.
- F12, F13: comment and sentence reworded.

Gate: `lym gate test --guards --tier 0 --tier 1` over `internal/hubview`, `internal/viewcli` and `internal/viewconfig` passed;
the self-check's changes passed the same call over `internal/hubview` and `internal/viewcli`.
Each comment reworded for the comment lint came after its gate run.
The gate reported that `--guards` over explicit targets ran no test of the other packages the branch's diff reaches.

## Self-check

- fix-code-correctness, LOW, re-exec window lets `open` spawn and time out: fixed as proposed (two free polls after a held lock).
- fix-code-correctness, noted outside its lens, `/h/<shortname>` doc row stale: fixed.
- fix-code-consistency, MEDIUM, other refusal pages of a hub still dead-end: fixed.
- fix-code-consistency, LOW, "one tab per layout" stale: fixed.
- fix-code-consistency, LOW, doc claims every layout page shows the name refusals: fixed by narrowing the sentence.
- fix-proposal, MEDIUM, F5 spawn during a re-exec: duplicate of the correctness finding, fixed.
- fix-proposal, MEDIUM, F3 names a parent directory as a hub: fixed with a Bolt checkout test.

## Disputed

## Deferred

## Rulings
