```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: per critical behaviour the diff adds or fixes, the test that would fail if it broke.

**Per critical behaviour:**

- **Non-root `Run` with an empty `Options.AptGet` installs nothing, and a Provision for a missing package gets a ready state with nothing installed.**
  This broke before (the apt-lock refusal).
  It is pinned by `TestRun/ANonRootServerWithNoPackageToolProvisionsWithoutInstalling` (`internal/farmserve/serve_test.go:527-553`).
  - The test runs `Run` in-process with `options()`, which sets `NonRoot: true` and no `AptGet` (`serve_test.go:182-191`).
  - On the base, `serve.go:175` defaults the tool to `apt-get`, so the install fails, the state is `Ready: false` and the test goes red.
  - The test does not depend on the host: `ToolLines` is stubbed, `DpkgStatus` is the checked-in recording, and after the fix no package tool runs.
  - It cannot hang: `provisions` hands the state into a channel with a buffer of 1 before it closes (`serve_test.go:143-147`), and `Run` ends only after that close, at the redial-floor wait (`waitRecorder{last: 1}`), so the `select`'s `default` case never fires early.
- **The `machine.provision` branch for no package tool** (`provision.go:465-468`): pinned by the same subtest, since `Run` feeds `installer.program` from `opts.AptGet` (`serve.go:327`).
- **A refused provisioning fails the .NET fixture tests at once instead of by command timeout.**
  This is test-side behaviour, carried by the helper `farmRig.awaitProvisioned` (`farmdotnet_integration_linux_test.go:220-239`) and exercised by the three fixture tests that call it.
  A helper that only tests use needs no test of its own: none needed.
- **Outside the non-root mode, an empty `AptGet` still defaults to `apt-get`** (`serve.go:175`): no test pins it.
  - Dropping the default would pass `TestRun`.
  - The root-mode fixture test uses the host's real `apt-get`, but it installs nothing on a host that already has `libicu-dev` and `libunwind8`.
  - The diff keeps this behaviour unchanged rather than adding or fixing it, and a break lands no wrong code and loses no data, so under this lens it is no finding.

**Narrow tests:**

- `ANonRootServerWithNoPackageToolProvisionsWithoutInstalling` is a subtest of the broad `TestRun`, not a test of its own.
- The broad provision table `TestProvisionInstallsTheLanguagesPackagesAndRefusesAToolStillBelowTheFloor` (`apt_integration_linux_test.go:191-239`) calls `machine.provision` directly. A row there would miss the root cause, which is `Run`'s default, and the table is tier1 behind a stand-in for `apt-get`. Placing the case in `TestRun` is therefore correct.
- The `provisions` helper change only adds the optional `states` channel, and the existing caller passes `nil` (`serve_test.go:501`).

**Findings:** none.

**Tool calls:**
1. Read `internal/farmserve/apt_integration_linux_test.go:190-250`, to judge whether the new subtest could be a row in the existing broad provision table, which my context did not show.

No throwaway repositories were created.
