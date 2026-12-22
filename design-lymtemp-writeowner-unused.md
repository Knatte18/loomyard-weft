# Remove lymtemp.writeSessionOwner with SessionDir or give it a caller

`lymtemp-writeowner-unused` · Note · enhancement, cwd

`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (`cmd/lym/testonlycode_linux_test.go`) reports that no main package reaches
`internal/lymtemp.writeSessionOwner` (`internal/lymtemp/session.go`).
Its one caller is `lymtemp.SessionDir`, which no main reaches either.

Remove it, together with `SessionDir`, or give it its first caller.
