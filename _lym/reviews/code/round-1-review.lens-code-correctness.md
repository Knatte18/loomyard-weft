```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with one concrete input, including a failure of each call it makes.

**Function / branch — case run — verdict**

- `langtable.parseMachine`:
  - nil block → `nil, nil`. Correct.
  - `machine: []` → non-nil `Machine` with no programs. Correct.
  - Missing name, missing docs, both routes, install without `bin_dir`, `bin_dir` `..`/`.`, no route and no requires, apt `Tool_1` → each refused. Correct.
  - apt package plus a stray `bin_dir` → accepted silently. Harmless.
- `langtable.IsDebianPackageName`: same regex as before; callers in `farmmachine.go` and `farmssh.go` call it unchanged. Correct.
- `TestShipped_MachineBlockOfEachRow`: a `tt.row` that `Lookup` does not find gives `Machine == nil`, and the loop `continue`s, so the pin passes silently (finding 5).
- `githubclient.CheckToken`:
  - Inside a tent → host-shell error.
  - Outside → `resolveToken` error or nil. Correct in itself.
  - Inside a tent, the consumer then misreports the way forward (finding 3).
- `machinesetup.RunProbe`:
  - Program exits 0 → trimmed stdout. Correct.
  - Program hangs → killed at 10 s. Correct only when no grandchild holds stdout.
  - Program leaves a child holding the pipe → `Output()` blocks forever (finding 1).
- `ownItems` / `judgeVersion`:
  - git missing → missing with the apt fix.
  - `git version 2.40.1` → below floor with the floor text.
  - `tmux next-3.6` → present, "does not parse".
  - tmux `-V` fails → missing with "its version does not read". Acceptable.
  - curl is skipped while `withInstall` is false. Correct.
- `programItem`:
  - Only on PATH, no probe → present, no fix.
  - Only in `bin_dir` → present with the new-shell fix.
  - In both → `bin_dir` copy probed, no fix.
  - Probe fails → missing with the install fix and docs.
  - Neither → missing. Correct.
  - A `rustfmt --version` probe through rustup's proxy can trigger a toolchain auto-install (finding 2).
- `programFix`: apt, install and none branches. Correct.
- `claudeItem`: absent → missing with docs. Correct.
- `tokenItem`:
  - Unresolvable → missing with the `gh auth login` fix. Correct.
  - Tent error → also gets `tokenFix` (finding 3).
- `accountItems`:
  - Nil → register-then-login fix. Correct.
  - Account with `LoggedIn` false → login fix. Correct.
  - `Accounts()` error → refused with no fix (finding 4).
- `kernelItems`:
  - ABI 9 and value `0` → both present.
  - ABI error (`EOPNOTSUPP`) → refused with tenter's way forward.
  - Value `1` → refused with tenter's way forward.
  - Reading `legacy_tiocsti` fails (file absent) → refused with no way forward. LOW, and the Landlock item already refuses on such kernels.
- `Report`:
  - Unknown `--language` → refused naming the rows, before any read.
  - `LiveHubs` error → whole report refused.
  - `Home` error → refused.
  - Hub load error → unchecked hub plus a warning, the others go on.
  - Toolchain `delta` → warning.
  - Scoper empty or unknown → cannot reach the warning, since `gateslot.LoadConfig` refuses it (`internal/gateslot/config.go:492`).
  - Repeated toolchain → refused by the config load (`config.go:521`).
  - Toolchain equal to the scoper → deduped by `add`.
  - No hubs → lym items only. Correct.
- `programNeeds.add` / `installs`: row with nil `Machine` → skipped; same needer twice → deduped. Correct.
- `Item.summarize`:
  - Present with requires → shows requires and docs.
  - Missing → shows fix and docs.
  - Present only in `bin_dir` → shows fix, no docs. Correct.
- `Result.Complete`: warnings alone (unknown toolchain) → true, as D5 allows. Correct.
- `runSetup`:
  - Report error → `output.Err`, exit 1.
  - Incomplete → `ErrFields` with the result, exit 1.
  - Complete → `Ok`, exit 0. Correct.
- `setupDeps.LiveHubs`: `recordDir` error propagated; entries mapped. Correct.
- `setupDeps.Accounts`: no keeper → `nil, nil`, which reads as an empty registry. Correct per D6.
- `hubSetupNeeds`:
  - `primeOfHub` error → propagated.
  - Gate load error → propagated.
  - Shuttle load error → wrapped by `TentingUnreadable`. Correct.
- `registeredAccounts` / `registeredAccountNumbers` refactor: behaviour unchanged. Correct.
- Setup verb wiring: `GetStringArray(LanguageFlag)` and `SetExit` with the code. Correct.

**Findings**

1. **MEDIUM · design · `internal/machinesetup/probe.go:316-318`**
   - `RunProbe`'s ten-second bound does not hold when the probed program leaves a descendant holding its stdout.
   - `exec.CommandContext` kills only the direct child, and `cmd.Output()` then waits for the pipe to close.
   - With no `cmd.WaitDelay` set, `lym machine setup` hangs with no bound.
   - The repository sets `WaitDelay` for exactly this case elsewhere: `internal/desktophook/window.go:34-35,103` and `internal/proc/memorycap_linux.go:71-74,128`.
   - Fix: set `cmd.WaitDelay`, and kill the process group.
2. **MEDIUM · design · `internal/machinesetup/items.go:177-178`, with the `rustfmt` probe at `internal/langtable/languages.yaml` (rust row)**
   - The probe runs `~/.cargo/bin/rustfmt --version`, which is rustup's proxy, in the verb's own working directory with the inherited environment.
   - Not checked on a machine here: rustup 1.28.1 and later auto-install the active toolchain by default, unless `RUSTUP_AUTO_INSTALL=0` is set.
   - So if the directory holds a `rust-toolchain.toml` naming a toolchain that is not installed, the probe can download and install it, possibly cut off at the ten-second kill.
   - That breaks D1's "writes … only the token cache and registry seed" and the docs' "installs nothing".
   - Evidence: the runner passes no environment or working directory (`probe.go:316`).
3. **MEDIUM · design · `internal/machinesetup/items.go:212-216`, against `internal/githubclient/token.go` `CheckToken`**
   - Inside a tent, `CheckToken` returns "run the command from a host shell", but `tokenItem` always sets `Fix = tokenFix` ("run `gh auth login`, or set GH_TOKEN").
   - The item's fix therefore contradicts the owner's way forward, which D6 says the item reports ("A refusal is reported with the way forward its owner names").
   - The state also reads `missing` rather than `refused`.
4. **LOW · design · `internal/machinesetup/items.go:223-226`**
   - When `Accounts()` fails, the item reads `refused` with the raw error as its detail and no fix or way forward.
   - The verb exits non-zero, but the operator is given no step.
   - D6 asks a refusal to carry its owner's way forward. The registry's error text may carry one, but nothing here ensures it.
5. **LOW · design · `internal/langtable/langtable_test.go` (new `TestShipped_MachineBlockOfEachRow`, the `row, _ := langtable.Shipped().Lookup(tt.row); if row.Machine == nil { continue }` loop)**
   - A pinned row name that the table no longer holds, or that was renamed, makes the per-row pin skip silently instead of failing.
   - The earlier loop flags a nil block only for rows that do exist.
   - Fix: fail when `Lookup` reports false.

No throwaway repositories were created.

Tool calls:
1. Grepped `internal/gateslot/config.go` and `template.yaml` for the scoper and toolchain handling. My context lacked whether `LoadConfig` validates the scoper, which decides whether an empty or unknown scoper can reach `Report`'s "farm toolchain" warning.
2. Read `internal/gateslot/config.go` lines 486–532. My context lacked whether `farm.toolchains` is validated against the table or for repeats.
