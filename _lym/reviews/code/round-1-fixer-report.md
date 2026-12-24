---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed last line, that a window with a home keeps it, contradicts the same package doc, which says a window moved by hand is rehomed; the sentence is limited to the window's own placement. The list of cases with no new home is split into two sentences for the comment line rule."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed lead-in ended the wholeEntries sentence with the colon that introduces the list of all layer operations, so the list read as the operations taking that flag; the list has a lead-in of its own, and the exceptions are one sentence each for the comment line rule."
---

## Changes

All changes are comment lines.
No test was added or changed, so there was nothing to red-check.

- F1, `internal/kwinplace/doc.go`: the homes paragraph says which windows take a home, which take none,
  and that a window's own placement never changes a home it has (fixed differently).
- F2, `internal/yamlengine/layers.go`: the `SetSparse` docstring limits the open-map value rule to a map without a shape,
  and states the value forms under a shape.
  `internal/configcli/doc.go` carried the same unlimited rule and is limited the same way.
- F3, `internal/weaverengine/run.go`: the last-rung claim of `finishRun` is limited to a re-entered verify stop.
- F4, `internal/yamlengine/set.go`: `SetValues` and `SetResult.Unknown` count a declared open map and every key under it as known.
  `SetSparse` in `internal/yamlengine/layers.go` now says that a declared open map's own path is known.
- F5, `internal/yamlengine/doc.go`: names which layer operations take `openMaps` and `wholeEntries` (fixed differently).

`lym loom lint-comments` against the merge base with the parent passes,
and `lym gate test --guards` passed over the changed packages before each set of commits.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, `internal/configcli/doc.go` still stated the unshaped value rule for every open map: fixed as proposed.
- fix-code-consistency, LOW, `SetSparse` left a declared open map's own path out of the known keys: fixed as proposed.
- fix-code-consistency, LOW, the kept-home sentence in `internal/kwinplace/doc.go` was unqualified: fixed as proposed.
- fix-proposal, LOW, the colon in `internal/yamlengine/doc.go` tied the operation list to `wholeEntries`: fixed as proposed.
- fix-proposal, LOW, "Otherwise it is a string" in `SetSparse` could read as covering a shaped map: fixed as proposed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
