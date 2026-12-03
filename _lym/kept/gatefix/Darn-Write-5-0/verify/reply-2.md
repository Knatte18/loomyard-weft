Fixed: `TestUpdate/ACallerOfAnotherBuildUpdatesTheFarmOnceItsActiveRunEndsAndHoldsEveryNewGrantTillThen`.

The restarted listener reused its stopped predecessor's address and files.
The predecessor's state record already named that address with no bind cause, so the start helper counted the new listener as bound at once.
A bind that then failed with the address in use (another process briefly holding it) was never retried and failed the test.

`farmkit.RestartListener` now removes the stale record and retries a bind that fails with the address in use for a minute.
The two restarts in `update_integration_linux_test.go` use it.

Left: nothing.
`lym gate test --gate darn-write` passes on tier1 and tier0 after the change.
