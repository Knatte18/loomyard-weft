No findings.

- F1: the `doc.go` rewording is correct; "but the `tier0` one" matches `noTier0Refusal`, which routes a non-prime session to its parent.
- F2: the change holds.
  - `ConfigDirs(location)` runs inside the closure and dereferences `location` only at call time; `location` is the same non-nil pointer `wire` used, so no new nil path opens.
  - The check now sees the Bolt checkout as `hardenPreflight` and the drift closure do; an unstatable checkout degrades to an empty `Board`, the documented base-layer behaviour.
  - `wiring.go` is still 1706 lines, at the cap in `cmd/lym/filelength_test.go:48`.
  - The only caller of `preflightGate` is `wiring.go:969`, updated.
- F3: the new `summary.md` wording is accurate, since pawl has a Finalize gate row that goes through `Config.Gate`; `lym loom validate-description` returned `ok: true`.

No throwaway repositories created.

Tool calls (1):
1. `wc -l`, a grep of `cmd/lym/filelength_test.go` and a `sed` of `internal/fabricengine/junctionnames.go`; the context lacked the post-edit `wiring.go` line count, the cap's value and the `ConfigDirs` body.
