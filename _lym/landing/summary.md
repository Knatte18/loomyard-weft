# Remove dobbyengine.LookupWindowPlacement, which no main reaches

`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` fails on `internal/dobbyengine.LookupWindowPlacement`:
only `tasksetting_test.go` called it, and no main package reaches it.
The function is deleted.

`beam.window_placement` stays a per-task setting, and `LookupWithSource` still reads it.
`doc.go` no longer lists `LookupWindowPlacement` among the setting readers and says the key has no lookup of its own.
The test helper `lookupAsText` and the window-placement subtest in `TestLookupTaskSettings` now read the key through `LookupWithSource`,
so the chain and precedence rows they cover are unchanged.

The alternative was to route the placement read in `reedcli/placewindowchild.go` through the function.
That read is left as it is: `reedcli/placewindowchild.go` is untouched.

## Check by hand

- `go test ./internal/dobbyengine ./cmd/lym` was not run for this description;
  the upkeep test named above is the one that should now pass.

## Merge danger

**Door:** two-way
**Blast radius:** dobbyengine
