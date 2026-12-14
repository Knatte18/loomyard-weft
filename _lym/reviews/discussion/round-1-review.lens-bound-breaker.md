```yaml
lens: bound-breaker
outcome: reported
```

Task: the bound-breaker lens. I attacked every bound, guard, ordering promise and claim about existing code in the decision record.

**Claims attacked**
- D1: the operator audience "refuses no caller". Held: `internal/clihelp/annotations.go` labels the audience and gates nothing.
- D1: "writes no tracked record and no config". Held. The token cache and shell-profile edits are untracked.
- D2: "An agent's Bash tool call has no terminal … the shell guard refuses the raw tmux and script commands that would give it one". **Broken**: there are other routes to a pty.
- D2: "sudo asks for its own password". Held for the apt route. **Broken** as a bound on the command route, which runs no sudo.
- D2 bound: "never a command from hub config or any other input". **Broken** in effect: the vendor scripts are fetched at run time.
- D3: the candidate query comes before `apt-get update`. **Broken** on a host whose package lists are empty.
- D3: `DPkg::Lock::Timeout=120` covers a first-boot dpkg lock. **Partly broken**: `apt-get update` carries no timeout, and the option's effect is unpinned.
- D3: `PATH` extended by `bin_dir` lets a later install find `cargo`. Held for the default directories. **Broken** when the operator sets an install-directory variable.
- D3 rationale: "apt covers lym's own tools and most rows". **Broken** for the typescript and dotnet rows.
- D3/D4: the command route runs on a fresh Ubuntu 24.04 machine. **Broken**: nothing installs the downloader the vendor scripts need.
- D4: the parser accepts a row without the block, and a shipped-table test requires it. Held.
- D4: the Go row gets no route because of `GOTOOLCHAIN=local`. Held (`internal/gocmdenv/doc.go`:4-6).
- D4: the farm's Debian package-name pattern is reused. Held (`internal/gatecli/farmssh.go`:142).
- D5: a scoper that names no row. Held: the load refuses it (`internal/gateslot/config.go`:492-493), and that lands on D5's warning path.
- D5: prime-only `shuttle.tenting`. Held as a stated bound.
- D6: "a logged-in Claude account" is checked through the registry. **Broken** on a fresh machine whose registry is empty.
- D6: login status needs "a new login-status member". **Broken**: the existing seam already reports it.
- D6: tenter v0.5.0 exports `LandlockABI`, `CheckKernel` naming Linux 7.1, and `CheckLegacyTIOCSTI`. Held (`tenter@v0.5.0/tenter/facade.go`:319-335, `internal/landlock/kernel.go`:13-15).
- D6: the githubclient token read runs `gh auth token` for up to five seconds. Held (`internal/githubclient/token.go`:58).
- Open risk: if the Rust row lands second, the shipped-table test catches a missing block. Held.

**Findings**

1. MEDIUM, design. D2's bound (decision-record.md:47-52) ignores other routes to a pty.
   - Only raw tmux and script are guarded; the guard table has no row for `expect`, `unbuffer`, `socat` or `ssh -t` (grep of `internal/shellguard/rows.go` found none).
   - The python preset sets `shuttle.deny_python: false` (`languages.yaml`:203), which lets an agent in a Python hub run `echo y | python3 -c 'import pty; pty.spawn([...])'`.
   - Both stdin and stdout are then a terminal and a typed yes reaches the prompt.
   - The apt route still stops at sudo's password, but the command route runs without sudo (decision-record.md:62). So an agent can run the vendor installers unattended.
   - Fix: state the real bound, which is the shipped commands alone plus sudo for apt. Alternatively, choose a stronger interactivity check, such as a controlling terminal of the session the operator owns.
   - Evidence: decision-record.md:48-52, 62; `internal/langtable/languages.yaml`:203; `internal/shuttleengine/template.yaml`:14.

2. MEDIUM, design. D2's bound on the installed commands (decision-record.md:47) leaves out what the fetched scripts do.
   - "never a command from hub config or any other input" is true of the command line, but the uv and rustup routes fetch and run `https://astral.sh/uv/install.sh` and `https://sh.rustup.rs` as they are at run time (Constraints, decision-record.md:132).
   - Nothing pins a checksum or version, and the bound says nothing about what the fetched code may do.
   - Fix: name the fetched scripts as outside lym's bound, or pin a version and hash.
   - Evidence: decision-record.md:47, 62, 132, 146.

3. MEDIUM, design. D3 queries apt candidates before `apt-get update` (decision-record.md:56-58).
   - On a host with empty or stale package lists, which is common for cloud and container images, every package reads "no candidate".
   - Every package is then reported as unknown and nothing is installed, including git, tmux and gh. The update that would have found them runs afterwards, or not at all when the batch is empty.
   - Fix: run `apt-get update` first, or query again after it.
   - Evidence: decision-record.md:56-58.

4. MEDIUM, design. D3 and D4 name no downloader for the command route on a fresh Ubuntu 24.04 machine.
   - The uv and rustup routes fetch over the network (decision-record.md:132), but lym's own list in D6 (decision-record.md:101-102) names no `curl` and no `wget`.
   - The exact `install` commands are left to Plan, with no non-interactive switch decided, such as rustup's `-y`.
   - It is also undecided whether rustup's profile includes `rustfmt`, and what `cargo install cargo-nextest` needs, such as `--locked` and a linker.
   - Fix: add the downloader to the apt list or to the row's block, and pin each command verbatim.
   - Evidence: decision-record.md:62-63, 83, 101-102, 132.

5. MEDIUM, design. D3's rationale "apt covers … most rows", together with the Constraints' noble list (`nodejs` 18 with `npm`, `dotnet-sdk-8.0`, decision-record.md:129), breaks for two rows. Both follow the same reasoning that gave Go no route.
   - typescript: the farm accepts no system node under `/usr` (`docs/typescript-hub.md`:272-274). Node 18 is also past its end of life.
   - dotnet: a worktree's `global.json` chooses the SDK (`internal/farmlisten/language.go`:210, `internal/farmlisten/provision.go`:63). apt's 8.0 fails a hub that names 9 or 10.
   - python: the farm needs a CPython that `uv python install` installed, not the system's (`docs/python-hub.md`:207-208). That makes apt's `python3` of little use.
   - D4 never states these rows' blocks.
   - Evidence: decision-record.md:70-71, 78, 129.

6. MEDIUM, design. D6's Claude check never fires on a fresh machine (decision-record.md:109, Goal/Scope :14).
   - `RegisteredAccounts` lists only numbered `~/.claude-account&lt;n&gt;` directories, which `seedNumbers` seeds. It never lists the default `~/.claude` (`claudeengine/accountregistry.go`:133-160, 165-178).
   - A new machine with no numbered account therefore gets no Claude item, and `claude` itself is never checked.
   - The goal's "a logged-in Claude account" goes unchecked, and the exit can be zero.
   - Evidence: `accountregistry.go`:133-178; `docs/getting-started.md` "Claude Code, logged in".

7. LOW, design. D6's "a new login-status member of the Claude engine" (decision-record.md:109) is not needed.
   - `shuttleengine.RegisteredAccount` already carries `LoggedIn`, which `RegisteredAccounts` fills through `loggedIn` (`accountregistry.go`:306-318, `accountpick.go`:26-33).
   - `internal/machinecli/cli.go`:143-157 already reads the registry through `shuttleengines.AccountKeeper`.
   - The support log's "no login-status member" (support-log.md:33) is a false premise.
   - Fix: use the existing field through the keeper.

8. LOW, design. D3's `apt-get update` (decision-record.md:56-57) carries no lock timeout.
   - The `DPkg::Lock::Timeout` option sits on the install alone, and the claim that it outlasts a first-boot lock has no observed result or pin.
   - On first boot, unattended-upgrades' own update can hold the lists lock, so the verb's update fails and marks every apt item failed.
   - The local `apt-config dump` shows the key exists, but no documentation was found under `/usr/share` to confirm its scope.
   - Fix: pass the option to the update too, and pin its behaviour.

9. LOW, design. D3's `bin_dir` lookup (decision-record.md:67-68, 75-76) breaks when the operator sets `CARGO_HOME`, `UV_INSTALL_DIR` or `XDG_BIN_HOME`.
   - The installers then write elsewhere, so a successful install re-checks as missing, and the exit is non-zero.
   - The Constraint states `~/.local/bin` and `~/.cargo/bin` (decision-record.md:132), unpinned.
   - Fix: run the installers with those variables set to the `bin_dir`, or state the bound.

**Tool calls**
- Grep of `internal/shellguard/rows.go` for script and pty forms: refused by the session guard because the pattern held the word tmux. Nothing read.
- Grep of `internal/shellguard/rows.go` for expect, unbuffer, socat, pty and ssh, and of the yaml files for `deny_python`: my context lacked which pty-giving commands the guard covers and the default of `deny_python`.
- Search of the apt man pages and `apt-config dump` for `Lock::Timeout`: my context lacked where the option applies.

I created no throwaway repository.
