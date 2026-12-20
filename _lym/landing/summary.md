# configcli tests: check the board re-render on the real-hub flow's hub

`internal/configcli` ranks among the costlier test packages by processes and git calls its tests start.
The test of the board re-render built a hub of its own;
its cases are now one step of `TestConfigOverRealHub`, and `boardrefresh_integration_test.go` is deleted.
Every case is kept, and no production code changes.

The saving is small: the package starts few setups per test, so folding sheds little, and only this one fold is made.

| `internal/configcli`, integration tests included | Before | After |
| --- | --- | --- |
| Processes started | 202 | 201 |
| Git calls | 202 | 201 |
| Top-level tests | 16 | 15 |

Two points about the shared hub:

- The re-render step leaves rendered board files untracked, and its default-layer writes uncommitted, in the Bolt checkout.
  It therefore runs after every step that needs that checkout clean.
- The retired-keys reconcile step now restores `profiles.yaml` on cleanup,
  because a later profiles write checks every profile and would refuse the planted retired one.

## Merge danger

**Door:** two-way
**Blast radius:** tests
