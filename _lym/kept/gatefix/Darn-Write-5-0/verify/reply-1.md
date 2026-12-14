All the listed failures are fixed in commit `05f7685ef`; none is left.

The cause was in the tests: their fixtures gave the worktree a `.git` directory, which makes it the prime, and a tented session in the prime is refused by design.
The fixtures now use a linked worktree.

- `TestTentAccount`: the listed session and revival cases.
- `TestRunner_StartsSessionsInTenter`: `AGitCheckPolicyRequiresThePanesScope`, `InAHubReadsBoltsConfigWithThisMachinesPathsAndProbesTheGuardedPaths`, `AWritableGuardedPathStartsNoSession`, `SwitchOnStartsInTenter`, `MissingLayersAreNoticed`.

The expected values follow the fixture: `LYM_CODE_STORE` and the git config and hooks paths name the common dir.
The guarded-path list in the hub case also gained the code store's `objects`, `refs` and `logs`, the git shim root and the host git policy root, which the check now probes.
No assertion was removed or loosened.
`linkedCheckout` and `writeTestFile` moved from `tenterreach_test.go`, which does not build on Windows, to `tenter_test.go`.

`lym gate test --gate darn-write` exits 0 and the worktree is clean.
