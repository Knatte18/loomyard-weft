```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: each decision of the machine-setup-helper record run on one concrete case, checking whether every step gets the data the step before it produces.

**Findings**

1. **MEDIUM — D3 (and the D1 re-check).** A user-level installer's program is still missing on the re-check, so the verb exits non-zero right after it worked.
   - Case: python hub, `uv` missing. The operator answers y and astral's `install.sh` puts `uv` in `~/.local/bin`. The re-check then runs `exec.LookPath("uv")` against lym's own `PATH`, which the installer never changed.
   - Unless `~/.local/bin` was already on `PATH`, `uv` reads as missing and the verb exits non-zero. rustup's `~/.cargo/bin` is the same, since it is only added once the shell sources `~/.cargo/env`.
   - D3 calls this "a program an install command placed outside `PATH`", but it is the normal outcome for both installers the record names, not an edge case. So D1's "checks every item again and prints the result" shows a false failure.
   - Fix: have the row's machine entry name where the installer puts the program, so the re-check looks there and reports "installed; add `<dir>` to PATH". Or state the re-start as the expected outcome.

2. **MEDIUM — D3 with Open risks (the Rust row).** An install command that needs a program installed earlier in the same sequence fails.
   - Case: Rust hub. The sequence runs rustup's installer, then the `cargo-nextest` install. If that install is `cargo install cargo-nextest`, it runs in a process whose `PATH` lacks `~/.cargo/bin`, so `cargo` is not found. D2 then stops the sequence.
   - Nothing in D3 or D4 orders commands across programs or carries `PATH` forward between them.
   - Fix: either let D4's install command depend only on what was there before the sequence started (for example nextest's prebuilt-binary download), or have the runner add each row's install directories to the `PATH` the later commands get.

3. **MEDIUM — D6 (Claude login item).** The seam that "checks each Claude account for a login through the shuttle engine seam" does not exist yet.
   - `claudeengine` runs `claude auth status` only in the unexported `runAuthStatus`, and only from the renewal paths `RenewLogin` and `RenewLoginAhead`, which take a run's `runDir`.
   - `shuttleengine.AccountKeeper` lists accounts but has no login-status call.
   - So the step D6 describes gets no input. The plan has to add an engine-side login-status member, which should be a decision and not left implicit.

4. **LOW — D1 with D6 (exit code).** The verb can stay non-zero for good on a healthy machine.
   - Case: a hub with `shuttle.tenting` on, on a kernel below Landlock ABI 9. D6 reports the kernel item but never installs it, and D1 exits non-zero "while any item is still missing or below its floor".
   - So an operator who decides not to use tenting on that machine still always gets non-zero.
   - Suggest making only installable or lym-required items set the exit status, or stating that report-only items count.

5. **LOW — D5.** "loads each hub's gate config the way other machine-wide verbs load it" names no step. No machine-wide verb in `internal/machinecli` loads gate config today.
   - The route that exists is the one `beamcli` uses: `gateslot.LoadConfig(fabricengine.ConfigDirs(prime))`.
   - Walking it: `hubregistry.Live` gives `HubPath`, the prime worktree must be derived from it (hubgeom), and only then can the config be loaded.
   - That works, but the record cites a precedent that doesn't exist. It should name the hub-to-prime-to-config route.

**Decisions walked**
- D1: two hubs (go and python) plus `--language typescript`. The merge and report work, apart from finding 1 on the re-check.
- D2: an agent's Bash call with no TTY reports only, and an operator at a TTY can install. Purpose met.
- D3: a python hub missing `python3` and `uv`. The apt route works; the install route fails (findings 1 and 2).
- D4: a row without a `machine` block is refused, and the `none` row has an empty list. Purpose met. The open risk for the Rust row holds.
- D5: hub, then prime, then `gate.scoper` plus `gate.farm.toolchains`. Purpose met, with the route left unnamed (finding 5).
- D6: git below its floor runs through `toolfloor.CheckGit` and is met. The token check through githubclient is met, though the resolver is unexported (`resolveToken`) and the plan needs an exported entry point. The Claude login check is not met (finding 3). The kernel check through `tenter.CheckKernel`/`LandlockABI` is met.
- D7: the fake runner gets the commands in order. Purpose met.

**Tool calls**
- Grep for `AccountKeeper` and a Claude login-status function: my context did not show whether an exported login check exists.
- Grep for `gateslot.LoadConfig` callers and its signature: my context did not show how a machine-wide verb loads a hub's gate config.
- Grep of `shuttleengines` for the `AccountKeeper` type: it returned nothing, which led to the call above.
