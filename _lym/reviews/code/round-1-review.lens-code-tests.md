```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, find the test row that fails if the behaviour breaks.

**Per behaviour, the test that pins it**

1. **The neutral global config refuses every transport but file** (`protocol.allow = never`, `internal/gitkit/hermetic.go:44-48`).
   Pinned by `TestHermeticGitEnv_AllowsOnlyTheFileTransportAndNoPrompts`, rows `HTTPSIsRefused` and `HTTPIsRefused` (`internal/gitkit/gitkit_test.go:92-93`).
   `HTTPIsRefused` fails on the old code. The tier-1 gate run passed.
2. **The file transport is still allowed** (`protocol.file.allow = always`).
   Pinned by every local-path fixture test in the suite, all of which clone, fetch or push over file paths, such as `hubforge.CopyHub` users.
   Nothing else is needed.
3. **HermeticGitEnv unsets a `GIT_ALLOW_PROTOCOL` inherited from outside** (`internal/gitkit/hermetic.go:80`).
   No row pins it (finding F1).
4. **`AllowHTTPTransport` widens one repository to the http transport** (`internal/gitkit/gitkit.go:77-80`).
   Pinned by the row `WidenedHTTPReachesTheRefusedPort` (`internal/gitkit/gitkit_test.go:94`).
5. **Each loopback-http opt-in.** Each is pinned by its own test's assertion, because `gitexec.IsTransportFailure` does not count `transport 'http' not allowed` as a transport failure (`internal/gitexec/transport.go:29-49`). A missing opt-in therefore turns "unreachable" into a plain error:
   - `TestHubCatchUp`: `errors.Is(err, ErrOriginUnreachable)`.
   - `TestPushOwedForCatchUp`: the prime is handed over.
   - `TestLandDeps_PullWithAnOwedLandingPush`: `TransientOf` equals `wantClass`.
   - `TestBattenIntegration_GoneTaskWorktree`: `report.Unreachable` is false and sleeps equal 1.
   - `TestWriteAdopt`, `TestSetOwners` and `TestBoard_SetStatusPushed`: `ErrOwnerOriginUnreachable`.
   - `TestPush_BoardReplay`: the backoff path.
   - The cleanup verb test: the "unreachable" warning.
   - `TestAdd_RetriesOriginProbesThatFailInTransit`: `wantTransport` and the sleep counts.
   - `TestPushPrimeCodeTip` and `TestPusherDeps_BoardPushCommitsTheBoardWrite`: `IsPushOwed`.
   - `TestReconcileOrigin_Judge`: `Unreachable` is true. The "no repository" row shows that a plain error is `wantError`.
   - `TestPushPairAnchored` owed rows: `PushFailureTransport`.
   - `TestPushFailureClasses`: a transport record.
   - `TestSpawnStatusPush`: an owed push.
   - `TestLandingDeps_LocalLanding`: unreachable rather than broken.
   - `TestRunOwnerVerdict`: `ownercheck.go:70` reads `report.Unreachable`, and the row fails on any error.
   - The webster reset test: its unreachable row.
6. **The opt-in in `TestRemoveLocal/APairWithNoSiblingAsksNoOriginEvenWithADeadOne`** (`internal/fabricengine/remove_localmode_integration_test.go:265`).
   No row can tell it apart, because the test asserts that origin is never asked, and a refused transport is just as dead. The opt-in is harmless and checks nothing. Not a finding.
7. **`provokedTransportError` passes `-c protocol.http.allow=always`** (`internal/fabricengine/executor_test.go:27`).
   Pinned by its consumer row `{"Transport", provokedTransportError(t), OutcomeTransportFailure}` (`executor_test.go:335`).
8. **`TestIsTransportFailure_RealGit` sets `protocol.http.allow`** (`internal/gitexec/transport_integration_test.go:27`).
   Pinned by its own transport-failure assertion. The tier-1 gate run passed.

**Findings**

- **F1 — LOW, design.** Location: `internal/gitkit/hermetic.go:80` and `internal/gitkit/gitkit_test.go:81-83`.
  Summary: no row fails if the unset of an inherited `GIT_ALLOW_PROTOCOL` is removed.
  - The `os.LookupEnv("GIT_ALLOW_PROTOCOL")` check fails only when the variable reaches the test binary.
  - In a normal run nothing sets it: the old failure came from HermeticGitEnv setting it itself, and the operator's environment here lacks it (the environment listing in context showed only `GIT_EDITOR`).
  - So deleting `os.Unsetenv` keeps the test green, while an operator value such as `file:http` would silently widen every test git again.
  - Fix: add a row that runs a child test binary, or a helper role, with `GIT_ALLOW_PROTOCOL=file:http` in its environment, and asserts that git still refuses `http://127.0.0.1:1/x` with `transport 'http' not allowed`.
  - Evidence: `internal/gitkit/hermetic.go:76-82`, `internal/gitkit/gitkit_test.go:81-83`.

The matched phrase `failed to connect to 127.0.0.1 port 1` holds on this host's git 2.53.0, where curl printed `Failed to connect to 127.0.0.1 port 1 after 0 ms: Could not connect to server`. A host proxy without a `no_proxy` exemption would make the row fail, never pass falsely, and that applies to every loopback test, so it is not a finding.

**Tool calls**
1. Read the assertions after the opt-ins in landpull, readopt, ownercheck, remove_localmode and executor: context held only the opt-in hunks.
2. Read the remove_localmode subtest name and the ownercheck table: needed to judge what those rows assert.
3. Grepped `RunOwnerVerdict` for its unreachable handling: its implementation was not in context. No output.
4. Grepped again with a wider pattern: the first search found nothing. No output.
5. Located `runOwnerVerdict` through `export_test.go`, and its `report.Unreachable` read at `ownercheck.go:70`: needed to know whether a refused transport would fail the row.
