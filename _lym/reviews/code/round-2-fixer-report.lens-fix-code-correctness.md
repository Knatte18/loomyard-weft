```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the F15 fix (`seedHaltedRun` in `internal/viewcli/hubs_test.go`, now setting the autonomy level through `configengine.Set`).

no findings

- **Traced path:** `ConfigDirs(h.Location)` with `LayerDefault` resolves to the Bolt checkout's `beam` file. The sparse write sets `autonomy: halts`. An error from `Set` reaches `t.Fatal`.
- **Test strength:** with `readHalt`'s level forced to `off`, `TestListHubs` failed on `inbox 1`, so the assertion depends on the level.
- **Uncommitted write:** unlike `SeedBoltConfig`, `Set` leaves the Bolt checkout dirty. The later `AddPair` and the page reads pass with it, and `TestListHubs` runs no verb afterwards that the dirty state would affect.

No further tool calls, and no throwaway repositories created.
