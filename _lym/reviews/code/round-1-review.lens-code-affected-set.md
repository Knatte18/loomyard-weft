```yaml
lens: code-affected-set
outcome: reported
```

**Lens: code-affected-set.** I traced everything outside the changed lines that the diff's changes force. All of it is covered; I found no BLOCKING or MEDIUM finding.

**Affected set per change**

1. **`serve` now runs `ProbeMachine` before `Run`, so a server without probe flags is refused off WSL.** Every test that starts `serve`:
   - `farmkit.ConnectFarm` (`internal/testkit/farmkit/farmkit.go:248`): covered. Through it, so are the `serve` functions in `ramroot_integration_linux_test.go:142`, `runsession_integration_linux_test.go:455` and `namespace_integration_linux_test.go:36`.
   - `farmlisten/server_linux_test.go:44,63,71,91`: covered.
   - `gatecli/farmrun_integration_linux_test.go:202`: covered.
   - `gatecli/farm_integration_linux_test.go:263`: covered.
   - `gatecli/pair_integration_linux_test.go:92`: covered.
   - `ramroot_integration_linux_test.go:99` and `restartScript`: covered.
   - `tools/deploy/main.go:133-139` only builds `lymfarm` and never starts it: nothing to change.
2. **Start script now passes `"$@"` after `serve`.**
   - `renderInstallProgram` (`internal/gatecli/pair.go:468`) quotes each line, so `"$@"` survives.
   - `renderPairCommand` runs the script with no arguments, so production behaviour is unchanged.
   - `gatecli/doc.go:384` was updated.
   - The `cmdline` check in `pair_integration_linux_test.go:104` still holds.
   - Covered.
3. **New exit codes 4 and 5, and the `--probe` mode.**
   - Documented in the `cmd/lymfarm/main.go` package doc and in `farmserve/doc.go`.
   - The unknown-mode message changed, and `farmlisten/server_linux_test.go:84` still only asserts that it names "serve".
   - `docs/overview.md:298` describes `cmd/lymfarm` by two of its modes. It never listed `commands` either, so it isn't an exhaustive list the new mode makes stale.
   - No `PATTERN`/`pattern/` text lists `lymfarm` exit codes.
   - Covered.
4. **`mountEntry` became the exported `Mount` (now with `Source`), and `mountTable` moved to `probe.go`.**
   - Readers: `PrepareRunNamespace` (`namespace_linux.go:65`), `readOnlyRemounts` and `TestReadOnlyRemounts` (`namespace_linux_test.go:51`).
   - No other reader found.
   - Covered.
5. **The seccomp error text gained `wsl --update`.** No test or doc asserts the old text (grep matches `sandbox_filter_linux.go:49,53` only). Covered.
6. **Runner `-probe` flag and `ParseRunnerArgs` taking zero run directories.**
   - The only caller is `cmd/lymfarm/main.go:206`.
   - `farmserve/doc.go` was updated.
   - Whether a test pins this belongs to the code-tests lens.
7. **`startRunner` refactored onto `launch.startInNamespaces`.**
   - Its only callers are `runsession.go` and `probe.go`.
   - The fallback warning now omits the run directory. Nothing reads that log field.
   - Covered.
8. **Repository rules.**
   - `PATTERN-child-processes`: `probeNamespaces` logs Info at spawn and teardown and waits on the process. Holds.
   - `PATTERN-test-isolation` (kit imports and only `lymbin.StartFarm` starting a farm or script): `farmkit/probes.go` imports only `os`, `path/filepath`, `strings`, `testing` and `scankit`. The probe test starts its `bash -c exec` wrapper through `StartFarm`. Holds.
   - `PATTERN-test-only-code`: `ProbeMachine`, `SelfCheck`, `DefaultProbes` and the readers are all reachable from `cmd/lymfarm`. Holds.
   - `PATTERN-test-stand-ins`: `sources.yaml` names the command, machine, date and version for each recording. A tier0 test runs the readers over every recording, and a tier1 contract test runs them over the host's tables. Septim's `wsl.conf` layout is the form the answer key's added entry gives. Holds.
   - `PATTERN-lym-files`: the new paths are OS files (`/proc/swaps`, `/proc/mounts`, `/etc/wsl.conf`), not lym files. Not applicable.
   - `PATTERN-code-conventions` (doc.go): the new `farmserve/doc.go` text describes the package's own behaviour, not a rule other code must follow. Holds.
   - `PATTERN-code-conventions` (named constants): see the NIT below.
9. **Commit messages and departures.**
   - The exit codes 4 and 5, the one-second bound and printing the handshake version (`farmwire.HandshakeVersion`, which is 1) all match the diff.
   - There are no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and the answer key asks for no bug fix.
   - No PATTERN changes were declared, so none had to land.
   - The change description names no tooling. `lym gate status` is the repository's own subject.

**Findings**

- **NIT · consistency** · `internal/farmserve/probe.go:404-406, 426-427, 443-445, 461-463`
  - The way-forward text repeats `.wslconfig`, `[wsl2]` and `` `wsl --shutdown` `` as inline literals across three or four messages, and `/etc/fstab` appears once inline. Meanwhile `wslConfFile` and `seccompWayForward` are named constants.
  - The names are Windows/WSL's own and stable, so I don't read them as names that can go stale under `PATTERN-code-conventions`' named-constants rule. I'm reporting them for the handler to rule on, not as a rule violation.
  - Evidence: `probe.go` diff lines 404-406, 426-427, 443-445, 461-463 (diff piece 003), and `pattern/PATTERN-code-conventions.md`, section "Named constants".

**Tool calls**

1. Grep of `internal` and `cmd` for every `serve` starter, every `StartFarm` call and every reader of the changed symbols. I needed to know who calls `serve` or reads the renamed symbols.
2. Grep of `PATTERN.md`, `pattern/` and `docs/` for `lymfarm` modes and exit-code text. These docs might describe the changed behaviour, and my context lacked them.
3. Read of `pair.go:455-485`, `docs/sandbox-howto.md`, `pattern/PATTERN-cli-cobra.md:36-50` and grep for start-script docs. These are readers of the start-script change and the `lymfarm` description.
4. Grep of `tools/`, `scripts/` and `Makefile` for `lymfarm` runners, and of docs for the start-script wording. I needed to rule out any production or dev runner of `serve` that skips the probe flags.
5. Read of `pattern/PATTERN-code-conventions.md`. Its background wasn't in the manifest, and I needed it to judge the named-constant and `doc.go` rules.
