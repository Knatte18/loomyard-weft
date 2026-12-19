```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that F1's doc change agrees with its siblings (lens fix-code-consistency).

Sets left unchecked: none. F1 was the only finding. Its set is the docs and code paths saying what goes through `SyncOptions.Context`, and I searched for those.

**MEDIUM**: the added line in `internal/fabricengine/fabric.go`, "A pull's remote calls go through it too.", is false for one of the field's two pulls.
- `Bolt.Pull` also takes `SyncOptions`. It uses `opts.Context` only for its `AdmitContext` call (`internal/fabricengine/bolt.go:368`).
- Its fetch runs through `newSnapshotReader("", nil)` with no `network` set (`bolt.go:380-381` into `fetchForPull`, `:399-403`), so it goes through the installed gate, not the carried one. `runPull(rec, reader, fetchErr)` receives no options either.
- `internal/battencli/catchup.go:302` calls `Bolt.Pull(SyncOptions{Context: ctx})`, so a caller reading the field doc would believe that fetch waits at `ctx`'s gate.
- The finding's proposed wording ("a pull's remote calls") has the same flaw. The `Fabric.Pull` doc (`pull.go:182-183`) is correct.
- A doc-only correction is to limit the sentence to the pull that carries its calls, for example "The remote calls of a Fabric's pull go through it too."

Outside my lens: whether the board pull's fetch in `catchup.go:302` should also wait at the pass's gate is a code question that this change did not alter.

Tool calls:
1. A grep of `internal` and `docs` for carried-gate and `opts.Context` wording. My context held only the `fabric.go` and `pull.go` spans.
2. A grep of `bolt.go`'s pull functions and of the carried-context uses in `fabricengine`. My context had not shown `bolt.go`.

No throwaway repositories created.
