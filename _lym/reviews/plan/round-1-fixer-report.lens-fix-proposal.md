Lens: fix-proposal. I challenged the reviewer proposals the fixer carried out as written: F1, F2, F3, F4, F5, F6, F7, F9, F11, F12, F14, F16, F17, F18, F19 and F20.

**1. MEDIUM: F1 (cards 8 and 11, the "first failed action's error" rule) returns the wrong error after a failure the flow reads past.**
- Card 8 now says `addSteps` keeps "the error of the first action whose outcome is not done … set once … never overwritten".
- The same card lists actions whose failure the rule reads past: `ActionStoreGCOff`, `ActionHookInstall` ("whose failure is logged and never read") and `ActionSeamCall`. Review F3's premise states that `AddRule` reads past `ActionHookInstall`'s failure, so that runner's error does reach `runRule` as an outcome that is not done.
- Concrete case: the hook install fails and the flow goes on, then `ActionJunctionWire` fails. `failure` still holds the hook-install error, because it is set once. `Add` then returns the hook error instead of today's `wire junctions: %w`, which breaks D5, and `TestAdd_GitFailureCarriesGitsOwnReason`-style mappings would see the wrong cause.
- Card 11 has the same gap: `cloneSteps` keeps "the first action whose outcome is not done", and its `ActionHookInstall` has "its failure logged and never read". The teardown cause handed to `teardownHub` would be the hook error.
- The rule should keep the error of the first failure the rule does not read past, or the read-past runners should log and return nil.

**2. LOW: the F2 overview bullet now contradicts card 9's records-switch inverse.**
- The overview now says "a failed action that recorded no effect gets no inverse".
- Card 9 still lists "`ActionRecordsSwitch` back to the records branch when one was checked out" on a records switch failure, whether or not that switch recorded an effect. Today's `rollbackSwitch` switches the records side back regardless (`checkout.go:109`).
- Either card 9 states that its records-switch runner records its effect (the switch or the created branch) even on failure, or the overview's rule is scoped to the flows it holds for.

**3. LOW: the F8 ruling and the F5 proposal leave a test builder's nil `Check` undefined.**
- Card 2 makes `regenerateHubWorkspace` run "the installed builder's `Check`".
- The rewritten `FailedRegenerationWarnsAndLeavesTheVerbResultAlone`, and the new subtest whose `Build` fails for a beam, each install "a builder whose `Build` returns an error" and say nothing about `Check`. Calling a nil func field panics.
- Card 2 should say either that fabric skips a nil `Check`, or that these test builders set `Check` to one that returns nil, as `installEchoWorkspaceBuilder` does.

No finding on the rest:
- **F7:** the echo JSON keeps fabric's relative slash paths, which `vscode.BuildWorkspace` only encodes, so `assertFolders`' path checks still hold on the decoded `folders`.
- **F12:** after the sequential stub rows, the parallel rows only read `LymBinary`, so there is no race.
- **F2, F3:** the hook fires after the creation is recorded, so the rollback is keyed correctly.
- **F11, F16, F17, F18, F19, F20, F4, F9, F14:** no concrete breaking case found.

Tool calls:
- Read `hubworkspace_integration_test.go:105-125`, `vscode/workspace.go`'s `BuildWorkspace`, and the `WorkspaceFolder` types. My context lacked `assertFolders`' path assertions and how folder paths are encoded, which I needed to test F6 and F7's echo-JSON decoding.
