```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I traced what reads, asserts or describes it.

**Per change: the set found, and whether the diff covers it**

1. **Farm modes move to `cmd/lym/farm.go` and are dispatched in `main` before the cobra root.**
   - Covered: `PATTERN.md` index line, `pattern/PATTERN-cli-cobra.md` (index line and background first line match), `docs/overview.md` tree, `farmwire` route test (`cmd/lym` admitted) with `PATTERN-gate-farm` background, `lymbin` package doc, `PATTERN-test-isolation` exemption text.
   - Not covered: the `cmd/lym/main.go` package doc names only a first argument `farm`. `main` also catches a bare `serve` or `--probe`, and only the PATTERN background says so (finding 3).
2. **`farmwire.FarmCommand` opens every mode** (runner argv, commands exec, restart, update probe, start script).
   - Covered: start-script contract test, `farmkit.ConnectFarm`, every integration argv, the namespace init-prefix assertion, the lost-client argv index shift (`argv[2]`).
   - The one place a binary of the old argument form can receive the new form, `restartAs` from `restorePrevious`, is a correctness question for the code-correctness lens, not this one.
3. **`lymdirs.FarmServerName` = `lym` replaces `selfexec.FarmBinaryName`.**
   - Covered: `farmserve` swap, `renderStartScript`, `lymbin.InstallFarm`, `pair_integration` `installed()`. The setup script's `pkill -f '^{install}/'` matches either name.
   - Kept on purpose, as the change description says: farm user, install dir, lock, pid, previous, log, `lymfarm-bin`, bootstrap request, forward-ready line.
4. **Removal of `selfexec.FarmBinary`, `ResolveFarmBinary` and `FarmBinaryName`.**
   - Covered: `gatecli` pair, start, listen and release machine; `tools/deploy`; `selfexec` doc; `farmserve` update import.
   - A tree search finds no caller left. `targetlist_test`'s `./cmd/lymfarm` is arbitrary fixture data.
5. **Message text "lymfarm build" becomes "lym build", and the "lymfarm:" prefix becomes "lym farm:".**
   - Covered: `relay_test`, `state_test`, `update_test` (`farmserve` and `farmlisten`), `update_integration` hold and refusal assertions, probe test messages.
   - No test or doc still asserts the old text. The `pair_integration:302` stand-in prints `lymfarm:` as a fake older binary's output, which is acceptable.
6. **Release drops the `lymfarm` part, the manifest digest, `Parts.Lymfarm` and `Machine.Lymfarm`.**
   - Covered: `farmlisten` release fetch and parts, release tests, `lymrelease` doc and tests, `farmwire` doc, `tools/deploy/release.go`.
   - Not covered: plural "binaries" wording stays in `lymrelease/manifest.go:25`, `tools/deploy/main.go:1`, `tools/deploy/main.go:119` and `tools/deploy/release.go:146` (finding 4).
7. **Deploy installs `lym` alone.**
   - Covered: `tools/deploy` doc, `docs/sandbox-howto.md`, `deploy-dev.cmd` (names no `lymfarm`).
   - The removed static-farm test's trailer is finding 1.
8. **Docs.**
   - Covered: `docs/gate-farm.md`, `docs/languages.md`, `docs/overview.md` (both passages), `farmdoc.go`, the `pair.go` and `farmssh.go` long help, `farmlisten` doc and `Options` doc.
   - The remaining "farm server binary" phrasings in `farmlisten/bootstrap.go`, `provision.go`, `update.go` and `farmserve/doc.go` describe a role, not a program, so they stay correct.
9. **Commit trailers.**
   - Checked all six `Loosened-Check` entries. Five hold. One does not hold for dev builds (finding 1).
   - The directive declares no PATTERN changes, so nothing is owed under "Declared PATTERN changes landed".

**Findings**

1. **MEDIUM, consistency.** Commit `43f70ec6`, trailer `Loosened-Check: TestBuildCommand_FarmIsStatic`.
   - Summary: the stated cause, "the farm runs the production lym, whose static link flags TestBuildCommand_ProductionLymLinksStatically checks", does not hold for a dev hub.
   - A dev hub sends its own dev lym. `lymProgram(true)` builds it with cgo and no static tags (`tools/deploy/main.go:147-157`), and the kept test's `DevLym` row pins that it is not static.
   - So the guarantee that the farm server runs on a machine with another C library is dropped for dev builds, and the trailer does not name that.
   - Evidence: diff 015, `tools/deploy/main.go` `lymProgram` and `main_test.go` `DevLym` row; the commit message.
2. **NIT, consistency.** `internal/farmlisten/update_test.go:78`.
   - Summary: the test name `TestAFarmIsSentTheFarmServerBinaryBesideLymWhenItsBuildDiffers` still says the binary sits beside lym, though `Options.FarmBinary` is now the hub's own lym (`run.go:52`).
   - Its renamed assertion `downWith("cannot read its own lym binary")` (diff 005) checks the new behaviour under the old name.
3. **LOW, consistency.** `cmd/lym/main.go:7`, the package doc.
   - Summary: the doc says only that a first argument `farm` runs the farm modes. `main` (`farmModeArgs`, `cmd/lym/farm.go:104-112`) also runs a bare first argument `serve` or `--probe` as a farm mode, and only `PATTERN-cli-cobra.md` records that.
4. **NIT, consistency.** `internal/lymrelease/manifest.go:25`, `tools/deploy/main.go:1`, `tools/deploy/main.go:119`, `tools/deploy/release.go:146`.
   - Summary: these still say "the binaries", though a release and a deploy now carry one binary, lym.
   - Evidence: the grep output from my second tool call.

**Tool calls**
- Searched the tree, excluding `_lym`, `.lym` and `docs/research`, for stale farm-binary references (`FarmBinary`, `BuildFarm`, `cmd/lymfarm`, `Lymfarm`, "beside lym"). My context held only an earlier search for bare `lymfarm`.
- Searched for plural "binaries" wording, `writeRelease`'s use of `destDir`, and the body of the `update_test` test. None of these were in the manifest.

I created no throwaway repositories.
