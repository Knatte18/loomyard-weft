```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines they touch, and whether the diff leaves any of it wrong.

**Per change, the set found and whether it is covered:**

1. **`Options.AptGet`: in the non-root mode, empty now means no package tool** (`internal/farmserve/serve.go:83-86,175`).
   - `cmd/lymfarm/main.go:225,241` passes `-test-apt-get` straight to `AptGet`. Its doc line at `cmd/lymfarm/main.go:61` was updated. "The mode" there points back to the `-test-root` mode introduced at line 50, so the line is accurate. Covered.
   - `internal/farmserve/doc.go:176-177` was updated, and `internal/farmserve/doc.go:87` (the non-root mode summary) does not contradict it. Covered.
   - `internal/farmserve/serve_test.go:499`: the AHelloLists subtest still sets `AptGet` to a missing path, which is non-empty, so its install still runs and fails as its comment says. Covered.
   - `internal/farmserve/apt_integration_linux_test.go:264` passes `-test-apt-get` explicitly, so its behaviour is unchanged. Covered.
   - `internal/farmserve/connection_integration_linux_test.go:38`, `apt_integration_linux_test.go:149,173,223` and `export_test.go:31` build `installer` directly and bypass `Run`. Unaffected.
   - The non-root serve start in `internal/testkit/farmkit/farmkit.go:282` and the gatecli farm rigs no longer reach the host's `apt-get`. No test in `internal/gatecli`, `internal/testkit` or `internal/farmlisten` asserts a non-root install or its "could not install" refusal; the only hit, `farmlisten/state_test.go:19`, is a literal state. Covered.
   - `docs/gate-farm.md:131` and `docs/overview.md:1102` describe the production farm, which is outside the non-root mode and unchanged. No edit is forced.
2. **The `machine.provision` branch for no package tool** (`internal/farmserve/provision.go:465-468`).
   - Its caller, `internal/farmserve/connection.go:226`, reports `Ready: down == ""` with `Installed: []`.
   - `internal/farmlisten/accept.go:154` then reads it as Provisioned.
   - `update_test.go:377,406` and `apt_integration_linux_test.go:226` call `provision` with `installer` set or with nothing to install. Unaffected.
   - The doc comment at `provision.go:441` was updated. Covered.
3. **`provisions` test helper signature** (`internal/farmserve/serve_test.go:118`). Its only callers are `serve_test.go:501` and `:536`, and both were updated. Covered.
4. **`farmRig.awaitProvisioned`** (`internal/gatecli/farmdotnet_integration_linux_test.go:220`). It is called from the dotnet, umask and root-mode tests, and all three were updated. It reads `farmlisten.ReadState` together with `Farm.Down` and `Farm.Provisioned` (`internal/farmlisten/state.go:128-132`), which are written at `accept.go:154` and `update.go:59`. Covered.
5. **Repo rules and commit messages:**
   - `PATTERN.md` declares no changes, so nothing was owed there.
   - PATTERN-test-isolation holds: farms still start through `lymbin.StartFarm` and `lymbin.StartRootFarm`.
   - PATTERN-test-only-code holds: the new helper is in a `_test.go` file.
   - PATTERN-code-conventions holds: the bound is a named constant.
   - The range has no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed. The `provisions` loop still ends on an error or on the first provision state; it no longer returns on other frames, but it does not loosen any assertion.
   - The `Root-Cause:` trailer on 45dc0c101 names the defect the diff removes, at `serve.go:175`.

**Findings:** none.

**Tool calls:**
1. grep for `provisions(` callers, `AptGet`/`-test-apt-get` users, and docs that mention apt-get: the manifest had no callers of the helper and no doc sweep.
2. grep for tests that assert installs or install refusals, plus the `apt_integration` flags and the `docs/gate-farm.md` context: needed to check for tests that relied on a non-root install.
3. Read the `cmd/lymfarm/main.go` doc context (lines 40-66), the non-root mentions in `farmserve/doc.go` and `farmkit`, and `systemPackages` per language: the manifest showed only the changed doc line, not what "the mode" refers to.

I created no throwaway repositories.
