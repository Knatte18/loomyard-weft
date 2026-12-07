```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. I checked which tests pin each critical behaviour the diff adds or fixes, and looked for narrow tests that should be merged into a broad one.

**Critical behaviour → test that pins it**

1. **Creel's widened command-inject rules.** A program may queue the remote-control command into any strand, a strand may queue it only into its own session, and every other sender, receiver or command is still refused with nothing queued. Pinned by the `TestStore_InjectAndHold` rows `InjectCommand_RefusesWhatIsNotAProgramToAnOrchStrandNorRemoteControl` and `InjectCommand_RemoteControlGoesToAnyStrandFromAProgramAndToItsOwnSessionFromAStrand` (`internal/creelengine/verbs_test.go`, diff 003 lines 56-101). Covered.
2. **Fixed bug: the daemon refused an RC click on a pane that runs no orch.** Pinned by the `program(batten)` → `alpha` row of the second subtest above. Covered.
3. **The RC click's command line must still pass the new flag-group rules.** If it did not, the RC button would break. Pinned by `TestRemoteControlOnVerb_QueuesForTheClientsPaneWithoutMarkingIt`, which runs `--socket --tmux --client` through cobra and asserts that the inject is unsigned and goes to the clicked pane (`internal/orchcli/remotecontrol_test.go:186`). Covered.
4. **Who may name which strand, what the command is signed as, and that it is queued in the target strand's hub and no other.** Pinned by `TestRemoteControlOnStrand` (diff 004 lines 504-636), through cobra over fake seams. Covered. The real `callerStrand` has no test of its own. That is not a gap that lands wrong state, because the daemon independently refuses a program claim from a non-orch pane (`identity.go` `resolveSender`).
5. **Reading a named strand's RC mark from the server-wide pane listing.** Pinned by `TestStrandRemoteControlVia` (diff 005 lines 91-140). Covered.
6. **`GoClient.WaitInject`.** The server's `wait-inject` verb is pinned by the existing `internal/creelengine/server_test.go:776`, `1402` and `1452`. The client method is a thin wrapper, and what it serves is reporting only, not critical.

**Narrow tests one broad test could hold:** none. The new creelengine cases are rows in the existing broad `TestStore_InjectAndHold` table. `TestStrandRemoteControlVia` and `TestRemoteControlOnStrand` each test their own function or mode, and no existing test covers either.

**Loosened checks:** none. The refusal test's empty-queue assertion now covers both `orch` and `alpha`, which is wider than before. In the click tests the inject log now prefixes the signer, which is empty there, so the expected strings still pin it.

**Findings:** none.

Throwaway repositories created: none.

Tool calls:
- Read `internal/orchcli/remotecontrol_test.go:160-235` and grepped the tests for `WaitInject`, `HubPathOf`, `wireOtherHub` and `callerStrand`. My context lacked the existing click test's argv, which shows whether the click flags still pass through cobra, and whether any test covers the new helpers.
