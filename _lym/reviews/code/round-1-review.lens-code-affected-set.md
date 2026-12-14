```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens for review round 1 of the `lym machine setup` diff, which checks what the change forces outside the lines it touches.

**Per-change affected set**

1. **Debian package-name pattern moved to `langtable.IsDebianPackageName`.** The set is `gatecli/farmssh.go` `farmSetupPackages`, `gatecli/farmmachine.go` `machineSetupPackages`, `langtable` `parseMachine`, and the `langtable` leaf allowlist (`io/fs` and `regexp` are stdlib). No other reference to `debianPackagePattern` is left. Covered.
2. **The `machine` block on `langtable.Row`.** The set is `languages.yaml` (every row), the `langtable` doc, the `languages.yaml` header comment, the `docs/languages.md` "What a row holds" and "The machine block" sections and the new-language steps list, `TestShipped_MachineBlockOfEachRow`, the `TestParse_RefusesAMalformedTable` rows, and the `machinesetup` report. Covered.
3. **`githubclient.CheckToken`.** The set is the `githubclient` doc, `PATTERN-github-auth` (token resolution only in `githubclient`, which holds), and the `githubclient` import allowlist (`internal/tenting` was already imported by sibling files). Covered.
4. **The `setup` verb under `lym machine` and `registeredAccountNumbers` split into `registeredAccounts`.** The set is the `machinecli` `cli.go` header, `Command` doc, group Short/Long, `doc.go` (verbs, envelope key `setup`, a `# Setup` section), `docs/overview.md` tree and module list, the `cmd/lym/sandbox_coverage_test.go` `machine` exemption, the `PATTERN-cli-cobra` background callee list, and the `README.md` main-commands table (optional; not forced). Covered.
5. **The `Item.line` key read by the readable summary.** The set is `output/summary.go` `lineKeys` and `labelKeys` (`name`, `line`), so each item renders one line. Covered.
6. **`machinesetup` now runs `tmux -V` itself (`RunProbe`) and judges git and tmux lines with `toolfloor`.** The set is the `toolfloor` package doc, `PATTERN-leaf-packages` § `internal/toolfloor`, `reedengine/tmuxfloor.go`, and `gitexec.VersionLine`. **Not covered:** the `toolfloor` doc still says only `gitexec` and `reedengine` run the probes (finding 1).
7. **Survey outcome.** The set is the `docs/research/harness-gap-survey.md` preamble and the `docs/research/README.md` index entry, as `PATTERN-research-preamble` requires. Covered.
8. **Commit messages and departures.** No commit in the range carries a `Pattern-Departure:` trailer. D7's single-runner rule is departed from for the git version read, which goes through `gitexec` (finding 2).
9. **Declared PATTERN changes.** The directive renders no declared-changes list, so there is nothing to check.

**Findings**

1. **LOW, consistency.** Location: `internal/toolfloor/doc.go:7`, which is outside the diff but made stale by it.
   - The `toolfloor` package doc says "gitexec and reedengine run the probes, keep their own process caches and own the Warn".
   - The diff adds a third prober, `internal/machinesetup/items.go` (`tmuxVersionFlag`, run through `RunProbe` in `ownPrograms`). It uses `toolfloor.CheckGit` and `CheckTmux` and reports an unparseable line as item detail instead of a Warn.
   - Evidence: `toolfloor/doc.go:7`, and `machinesetup/items.go` lines 31–44 and 140–154 of the diff piece.
   - Fix: name `machinesetup` among the probers, or word the sentence so it names no fixed set of callers.
2. **LOW, consistency.** Location: commits `f3daaaf39` and `8d296009b` (`internal/machinesetup/probe.go` `HostDeps`, `GitVersionLine: gitexec.VersionLine`).
   - The answer key's D7 says every version read this part starts goes through the one `machinesetup` runner.
   - The git version line instead goes through `gitexec.VersionLine`. `PATTERN-gitrepo-client-boundary` does make that necessary: git runs only via `gitexec`.
   - Only `_lym/landing/summary.md` explains the difference; no commit carries a `Pattern-Departure: PATTERN-gitrepo-client-boundary` trailer.
   - Evidence: `probe.go` diff line 303, the `git log` output (no trailers), and `gitexec/gitexec.go:216-236`.
   - Fix: record the departure in a `Pattern-Departure:` trailer on a new commit, or accept it with a ruling.

No throwaway repositories created.

Tool calls:
1. Grepped `debianPackagePattern` and `IsDebianPackageName` references, docs listing the machine verbs, and the `toolfloor` "run the probes" wording, to find members of the affected set the manifest lacked.
2. Grepped `PATTERN-leaf-packages`, the `langtable` and `githubclient` import allowlist tests, `githubclient`'s `tenting` imports, the `PATTERN-language-table` block rules and the `tent-exits` kernel rules, to check import-set and table rules for the new imports and field.
3. Read `PATTERN-leaf-packages` § `toolfloor`, the `PATTERN-github-auth` token rule, the `PATTERN-test-isolation` tmux rule and the `PATTERN-reed-panes` probe mentions, to see whether the rule documents describe who probes and who may start tmux.
4. Grepped docs, code and README for `lym machine start` listings, to find verb lists the new verb should join.
5. Read the README main-commands table and grepped the docs for prerequisites, to judge whether a verb list or a prerequisites doc was left stale.
