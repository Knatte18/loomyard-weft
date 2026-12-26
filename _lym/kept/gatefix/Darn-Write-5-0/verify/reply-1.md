Fixed: `TestAFarmUsersServerFollowsTheReleaseItsOwnMachineHolds` in `internal/farmlive/ownfarmserver_integration_linux_test.go`.

The cause was a race in the test, not in the change under gate.
A periodic sync already under way could offer the server release 2 after the test had deployed release 3 and restored the farm role.
The server then started on release 2 and updated itself to release 3, which records no failed release.
The logins (`release-install start stop start stop`) and the start log match this reading.
The test now waits for a full sync after that deploy, and its assertions are unchanged.

The fixed test passes on its own, and `lym gate test --gate darn-write` then exited with no failures.
`lym loom lint-comments --base abefe035a46e217fe93ccb6c5db76c55bfa611d6` passes.
The fix is committed as `fix: have the farm server test wait for the shared release before it restores the farm role`.
No failure is left.
