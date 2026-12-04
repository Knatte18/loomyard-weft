```yaml
lens: code-scope
outcome: reported
```

Task: map each change in the diff to the board entry's goal points (code-scope lens).

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries.
- **G1:** find why a non-root test farm runs `apt-get update` against the host's lists. Make the test farm skip the install, or fake the package check, so that both tests (`TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` and `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests`) reach the farm again.
- **G2:** when a test farm still cannot provision, the fixture test fails at once and names the provisioning error, never by its command timeout.

**Changes, each with the decision it traces to:**
- **C1** — `internal/farmserve/serve.go:175`: `Run` no longer defaults `AptGet` to `apt-get` in the non-root mode. The `Options.AptGet` doc (`serve.go:83-86`) changes with it. Traces to G1: this is the root cause, and the fix is the "skip the install" the entry offers. The non-root mode is set only by `-test-root` (`cmd/lymfarm/main.go:258`), so the skip reaches test farms alone. That matches "make the test farm skip".
- **C2** — `internal/farmserve/provision.go:465-468`: when the program is empty, `machine.provision` logs the missing packages and serves without them. The doc at line 441 and the field comment on `installer.program` change with it. Traces to G1.
- **C3** — `internal/farmserve/doc.go` and the doc comment for `-test-apt-get` in `cmd/lymfarm/main.go`: forced by C1 and C2, which made these docs stale.
- **C4** — `internal/farmserve/serve_test.go`: the `provisions` helper gains a `states` channel, its existing caller passes `nil`, and the new subtest `ANonRootServerWithNoPackageToolProvisionsWithoutInstalling` is added. Forced by C1 and C2, as their test.
- **C5** — `internal/gatecli`: adds the constant `farmProvisionBound` and the method `farmRig.awaitProvisioned`, called after the farm starts in the three .NET fixture tests:
  - `farmdotnet_integration_linux_test.go:253`
  - `farmdotnetumask_integration_linux_test.go:27`
  - `farmdotnetrootmode_integration_linux_test.go:73`

  Traces to G2. The entry says "the fixture test" without naming which. The root-mode test is a .NET fixture test that provisions the same packages, so it falls under G2 and is not unrequested scope.

**Decisions, each with the changes that build it:**
- G1: built by C1 and C2, with C3 and C4 forced by them.
- G2: built by C5.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point has a change that builds it.

I made no tool calls and created no throwaway repositories.
