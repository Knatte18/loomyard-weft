```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked the set each changed behaviour forces outside the touched lines.

**Per change, the set found, covered or not**

- **The server no longer installs OS packages** (`provision.go` installer removed; `machine.provision` serves without what it lacks).
  - Covered: `farmserve/doc.go` Provision section, `cmd/lymfarm` doc, `docs/gate-farm.md` "What the farm installs itself", `docs/overview.md`, the `gateslot/template.yaml` packages comment, `langtable.Farm.SystemPackages` comment, `gateslot/config.go` `Packages` comment, `farmkit` doc, the apt test files and testdata.
  - Not covered: `internal/gateslot/doc.go:129`, `internal/farmserve/language.go:158`, `docs/languages.md:67`, `internal/farmlisten/state.go:145`.
- **`farmwire.ProvisionState.Installed` removed.**
  - Covered: `farmlisten/accept.go` log line, `pairing_test` field names, `connection.go`, `serve_test`, `update_test`.
  - No other reader found; `.Installed` hits elsewhere are `adoptcli`'s own type.
- **The SSH destination must be `lymfarm`, never root** (`resolveSSHTarget`, refusal texts, `CheckFarmSSH` example, pair and start help).
  - Covered: `farmdoc.go`, `pair.go` help and flag, `runFarmStart` refusal, `gateslot/config.go` guided error, `template.yaml`, `docs/gate-farm.md` (pairing and tailnet examples), `docs/overview.md`, `pair_integration_linux_test`.
  - `gateslot/config_test.go:684` still decodes `ssh://root@farm.lan:2222`. That is fine: decode does not refuse a root user; `resolveSSHTarget` does.
- **The "stop as root" way forward becomes "as the farm user"** (`runningError`, `farmSlotsLine`, `noRootRefusal`, `prepareRAMRoot` warning, start help).
  - Covered: `serve_test` rows, `docs/gate-farm.md`. No other test asserts the old texts.
- **Toolchain parent moves to `/var/lib/lymfarm-toolchains`.**
  - Covered: `lymdirs` comment, the setup script, the docs migration paragraph (old dirs and the `*.lock` glob match the lock names, which are joined under the parent).
  - Covered: `failurereport_test.go:309` and `findtoolchain_test` use old or relative paths only as fixture strings.
- **Root mode, run user, `StartRootFarm`, `-test-apt-get` and `NonRoot`→`StandIns` removed.**
  - Covered: `PATTERN.md` `PATTERN-test-isolation` line and background, `lymbin` doc, `export_linux_test`, `runner_integration`, `runsession_integration`, `serve_test` `options`, `gaterun` and `gatecli` doc comments on the core limit, `runner.go` `runShell` comment.
  - No leftover symbol references outside `docs/research`, which are point-in-time reports.
- **Runner masks of the install dir and stores, and cleared ambient capabilities.**
  - Covered: `farmserve/doc.go` Runner and Farm-user sections, `serve.go` `Options.Steps` comment, the `PATTERN-gate-farm` background clause.
  - That clause overstates its test: see finding 5.
- **RAM root kept as found (no resize); stores made at start.**
  - Covered: `farmserve/doc.go` RAM root section, `ramroot_linux.go`, `ramroot_integration_linux_test`.
- **PATTERN changes.**
  - `PATTERN.md` `PATTERN-gate-farm` and `PATTERN-test-isolation` lines match the constraints rendered in the directive; both backgrounds were updated.
  - My directive lists no separate declared changes, so there was nothing further to check.
- **Commit messages and departures.**
  - No `Pattern-Departure:` trailers.
  - The `Loosened-Check:` trailer for `TestServerReusesItsRAMRoot` names a tightening, not the dropped assertion: see finding 6.

**Findings**

1. MEDIUM, consistency: `internal/gateslot/doc.go:129` still says the farm installs any package it lacks before it grants a run.
   - The farm now installs nothing and serves without a lacking package (`internal/farmserve/provision.go` `provision`, per diff 006 lines 762–776).
   - Fix: say the farm machine's setup script installs them, and a farm that lacks one serves without it.
2. MEDIUM, consistency: `internal/farmserve/language.go:158`, the `systemPackages` doc, still says "The farm installs them for a caller of the language beside the packages the caller names."
   - Same evidence as finding 1. The diff updated the twin comment in `internal/langtable/langtable.go` but not this one.
3. MEDIUM, consistency: `docs/languages.md:67` still says "`system_packages` are the OS packages a farm installs for a caller of the language."
   - It should name the setup script `lym gate farm pair` writes, as `docs/gate-farm.md` now does.
4. LOW, consistency: `internal/farmlisten/state.go:145` still lists "a package it failed to install" among a farm's down causes.
   - No provision path yields an install failure any more (diff 006, `provision` returns only the restarting, toolchain-keep or tool-floor causes).
5. LOW, consistency: `pattern/PATTERN-gate-farm.md`'s new clause says `internal/farmserve`'s namespace tests hold that every runner masks "the server's install directory and stores".
   - `TestRunnerNamespacesAndMounts` asserts only the install directory (`installdir` empty) and the capability sets (diff 006 lines 306–321).
   - The tree and build store masks are held only by the `ServerFileMasks_*` rows in `TestRun` (diff 008 lines 107–123).
   - Fix: name that test for the stores, or extend the namespace test.
6. LOW, consistency: commit `9768784a8`'s second `Loosened-Check:` trailer names "expected entries gained builds and trees", which adds checks.
   - The assertion it removed, the third server's "refused its new size" log line and its `sed 's/^/log /'` capture (diff 006 lines 230–270), is not named.
   - The removal follows the deleted resize behaviour, but the trailer misdescribes what was loosened.

No throwaway repositories created.

Tool calls:
1. grep for stale references to removed behaviour (non-root mode, run user, apt-get, `Installed`, resize) across Go, md and yaml: my context had no repo-wide search for these.
2. Read `pattern/PATTERN-research-preamble.md` and the septim-farm-trial preamble: to judge whether the deleted apt recordings force a research index update. They do not; the reports are point-in-time.
3. grep for package-install wording and toolchain path mentions, plus `docs/gate-farm.md` lines 94–140: the docs and comments outside the diff were not in my context.
4. grep `farmlisten` and `farmwire` for install wording, and read the two stale doc spans: the hub-side comments and `language.go`/`gateslot/doc.go` were outside the manifest.
