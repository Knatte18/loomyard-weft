# TestRemove_UnreachableOriginFailsClosed doc comment says the worktrees stay while the test asserts they are gone

`unreachable-origin-test-doc` · Note · bug, fabric, testkit

Depends on: [`fabric-core-records-guards`](design-fabric-core-records-guards.md)

## Seen

After `fabric-core-teardown` (2f6e79a6b), the doc comment of `TestRemove_UnreachableOriginFailsClosed`
(`internal/fabricengine/remove_archive_integration_test.go`) says both worktrees and branches stay,
while the test body asserts the worktrees are gone. The board tidy of 2026-11-29 08:49Z checked this on main.

## Idea

Rewrite the doc comment to say what the test pins: the worktrees are removed and the branches stay when origin cannot be reached.
