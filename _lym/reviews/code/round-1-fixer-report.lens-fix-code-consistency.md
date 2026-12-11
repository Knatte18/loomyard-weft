Checked F1–F4 for twins the fix left behind in callers, tests and docs that use the changed code.

Unchecked sets: none. I re-ran the searches for F1 (every `RunState` caller and every escalation-drop wording) and F2 (every "newest Bouncer row" wording). F3 and F4 each name a single site.

- F1: the module's own wiring (`internal/beamcli/dobbyautonomy.go:95`) and the test world (`internal/autonomyengine/module_test.go:115`, `:166`) are the only `Deps.RunState` users, and both have the four-value signature. No beamcli test calls `pairRunState`. Every wording of the escalation drop agrees with the halt-key comparison: `internal/autonomyengine/doc.go:109-111`, `internal/autonomyengine/settled.go:29-32`, the `Deps.RunState` doc, `docs/overview.md:2414` and the summary's What changes and Design decisions bullets. The `dispatch` doc ("whose run has left that stop is dropped") still holds. No other `escalationStamped` user remains.
- F2: the only doc wording of the history walk is now `internal/loomcli/circling.go:355`. The circling.go file header, the accept help text, the `internal/loomcli/doc.go` lines and the overview line at 1650 describe only the settled answer, not the walk, so they still agree. The summary's What changes and Tests bullets match the new behaviour.
- F3 and F4 have no siblings outside their own lines.

no findings

Tool calls:
1. A broad grep for `RunState` and the changed wordings across `internal`, `docs` and `contracts`. The context did not show every user of that name or wording, and the output was too large to use.
2. The same grep narrowed to the changed packages, `docs` and `contracts`, plus `git diff --stat` from the base commit, to list every file the fix touched. The first grep's output was unusable.

No throwaway repositories created.
