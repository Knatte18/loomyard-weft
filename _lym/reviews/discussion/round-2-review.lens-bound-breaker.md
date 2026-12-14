```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I attacked every bound, guard, ordering promise and claim about existing code in the decision record.

**Claims attacked**

1. D1: the presence rule (`PATH` or `bin_dir`) means "present" is the right answer for the hub. **Broken** for rows with no install route (finding 2).
2. D1: the operator audience "refuses no caller". Held.
3. D1: the only writes are the token cache and the registry seed. Held: `seedNumbers` writes only when no record exists.
4. D2: an agent's Bash call has no terminal (observed with `test -t`). Held.
5. D2: the shell guard refuses raw `tmux` and `script`. Held: the `tmux-script` rows in `rows_integration_test.go:350-357`.
6. D2: "The apt route needs `sudo`'s password". **Broken** on a sudoers `NOPASSWD` setup (finding 4).
7. D2: other routes to a pty are not refused. Held as a conclusion.
8. D3: candidates are queried after `apt-get update`. Held.
9. D3: a below-floor git joins the install, and `apt-get install` upgrades an installed package. Held.
10. D3: "a failed install command marks its program failed". **Broken** for the piped `curl … | sh` commands (finding 1).
11. D3: "so rustup's `cargo`, not an older one on `PATH`, serves a later `cargo-nextest` install". **Broken** when apt's cargo is on `PATH` (finding 3).
12. D3: a second run from an old shell reads `.cargo/bin` and `.local/bin` and installs nothing twice. Held.
13. D3: "A failed apt step … the command route still runs". Held as stated. If `curl` was in the failed apt batch, every command fails and each failure is reported.
14. D3/Constraints: a held lock fails the apt step. Held.
15. D5: prime-only config is a stated bound. Held.
16. D6: `shuttleengines.AccountKeeper(configengine.Dirs{}, …)` reaches the Claude keeper, and an empty registry comes back on a machine with no `~/.claude-account&lt;n&gt;`. Held: `shuttleengines.go:151-158`, `accountregistry.go:134-159`.
17. D6: tenter v0.5.0 exports the three kernel judges. Held: `tenter/facade.go:319-335`.
18. Scope Out: "Go and a C toolchain are there already". **Broken** (finding 5).
19. Constraints: tmux 3.4 on noble is "not confirmed". The fact is already pinned in the repo (finding 6).

**Findings**

1. **MEDIUM, design, `_lym/discussion/decision-record.md:83` and `:87`.** A piped install command never fails, so a failed download reads as a successful install.
   - Commands run through `sh -c`, which is dash on Ubuntu and has no `pipefail`. A pipeline's exit status is that of its last command.
   - Counterexample: no network. `curl -LsSf https://astral.sh/uv/install.sh` exits 22, `sh` reads empty stdin and exits 0, so the command "succeeded".
   - D3:89 then reports uv still missing and blames `UV_INSTALL_DIR`/`XDG_*`, a false cause with the wrong way forward.
   - Fix: decide that each `curl … | sh` command runs so a download failure fails it. Either download to a file first and then run it, or run under `bash -o pipefail -c`. Add a failed-download row to the install-flow criterion.
   - Evidence: D4 lines 119 and 125 (piped commands), D3 lines 83 and 89.

2. **MEDIUM, design, `_lym/discussion/decision-record.md:34` (D1) with D4:112-124.** A toolchain the record itself calls unusable for the hub reads as present, and the verb exits 0.
   - The presence rule is `PATH` or `bin_dir` only. These all read present:
     - a `/usr/bin/node` from apt, which `docs/typescript-hub.md:273-274` says "is no toolchain a farm can be sent";
     - an apt `dotnet` whose SDK is not the one `global.json` names (`internal/farmlisten/language.go:210`);
     - a `go` older than the hub's `go.mod`, under `GOTOOLCHAIN=local`.
   - D4 cites each of these as its reason for giving no route, yet the report says "present" and the Goal of finding what the machine lacks for its hubs is missed.
   - Fix: judge each such row's program by the hub's toolchain read in the prime, the way `farmlisten.CallerToolchain` reads it. Or state as a bound in D1/D4 that presence does not judge the toolchain kind or version, and print the row's docs link beside a present no-route program.
   - Evidence: `internal/farmlisten/provision.go:59-74` (`CallerToolchain` refuses a system node or a non-uv Python), `docs/typescript-hub.md:269-274`.

3. **MEDIUM, design, `_lym/discussion/decision-record.md:84-85` (D3) with D4:125-127.** The Rust route fails on a machine that has noble's apt cargo.
   - Counterexample: `/usr/bin/cargo` 1.75 from apt, no `~/.cargo`. `cargo` is present on `PATH`, so the rustup command never runs and `.cargo/bin` is neither "present in its bin_dir" nor "installed this run".
   - `rustup component add rustfmt` then fails because there is no rustup. `cargo install --locked cargo-nextest` runs with cargo 1.75, which the record's own Constraint (line 189-191) says cannot build it.
   - Every re-run repeats both failing commands. The record's ordering claim fails, and no way forward (install rustup over the apt cargo) is named.
   - Fix: decide what happens when a row's earlier program is present only outside its `bin_dir`. Either treat the rustup-installed program as present only in its `bin_dir`, or report that the installed `cargo` is not rustup's and name the way forward. Add the case to the install-flow criterion.

4. **LOW, design, `_lym/discussion/decision-record.md:55` (D2).** "The apt route needs `sudo`'s password, typed at the terminal" is false where sudoers sets `NOPASSWD`, which is common on cloud Ubuntu images for the default user.
   - There, an agent that builds a pty (D2:60-62) also runs the apt route with nothing in its way.
   - Fix: state the bound as "needs whatever `sudo` asks of the user, a password unless sudoers lets the user skip it".

5. **LOW, consistency, `_lym/discussion/decision-record.md:22` (Scope Out).** The premise "Go and a C toolchain are there already" is false.
   - lym has no cgo (`import "C"` appears nowhere under `internal/` or `cmd/`), so building lym needs no C compiler.
   - D6:149 gives `cc` an apt route through `build-essential`, contradicting the Out line.
   - Fix: drop "and a C toolchain" from Scope Out. `cc` stays one of lym's own items, since `internal/testcover/runner.go:68` runs with `CGO_ENABLED=1`.

6. **LOW, design, `_lym/discussion/decision-record.md:182-183` (Constraints).** noble's tmux 3.4 is recorded as unconfirmed, yet the repo pins it: `internal/toolfloor/doc.go` states "GitFloor is 2.43.0 and TmuxFloor is 3.4, the versions Ubuntu 24.04 ships".
   - Fix: cite that doc as the pin and drop the "did not load to confirm" clause.

Tool calls:
- `shuttleengines.AccountKeeper`, `claudeengine.seedNumbers` and the `AudienceOperator` annotation: the manifest held only the caller in `machinecli`, not the lookup, the seed or the audience text.
- A grep for `-race`/`CGO_ENABLED` and the `script` guard form: needed to test the Scope Out claim about a C toolchain and the guard row's shape.

No throwaway repositories were created.
