# dobbyengine.LookupWindowPlacement is reached by no main

`lookupwindowplacement-dead` · Task · enhancement, dobby · running · Code-Burler-Review

## Seen (2026-12-03, upkeep gate after 752960a0d)

`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (`cmd/lym/testonlycode_linux_test.go:98`) fails:

```
internal/dobbyengine/tasksetting.go:139:6: internal/dobbyengine.LookupWindowPlacement is reached by no main package of the module
```

`LookupWindowPlacement` in `internal/dobbyengine/tasksetting.go` is called only from `tasksetting_test.go`.
It is also named in the list in `internal/dobbyengine/doc.go`.

## Idea

Remove `LookupWindowPlacement` with the tests that test only it, or give it its first production caller,
such as the placement read in `reedcli/placewindowchild.go`, if that read should go through it.
