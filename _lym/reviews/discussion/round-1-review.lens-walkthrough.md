```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: each decision's mechanism run end to end on one concrete case, end state checked against the decision's purpose.

**Walkthrough list**
- D1, fresh Ubuntu 24.04 machine before its first clone, `lym machine setup --language rust`. Purpose **not met**: no Claude item appears at all (finding 4). The rest of the flow holds.
- D2, an operator at a terminal answering `y`, and an agent's Bash call with no terminal. Purpose met for both cases. Bounds are the bound-breaker lens's job.
- D3, apt route on a fresh cloud image whose apt lists are empty. Purpose **not met** (finding 1).
- D3, command route for Rust on a fresh 24.04 desktop. Purpose **not met** (findings 2 and 3).
- D3, re-run after a partial first run, with cargo present only in `~/.cargo/bin`. Purpose **not met** (finding 3).
- D3, git below its floor joining the apt list, on noble and on an older Ubuntu. Purpose **not met** (finding 5).
- D4, every row's block: the Rust row on branch `lang-rust-row`, plus the typescript and dotnet rows given apt routes per Constraints. Purpose **partly met** (findings 2, 6 and 7).
- D5, a Go hub whose prime sets `gate.farm.toolchains: [dotnet]`, and one naming a non-row. Held for a real row; the unknown name is unhandled (finding 8).
- D6, account check on a machine with an empty registry, and a login check where one already exists. Purpose **not met** for the empty registry (finding 4). The new member is redundant (finding 9).
- D6, kernel items on the 24.04 baseline kernel 6.8 with a tenting hub. Held: the item stays failing by design, and D1 names turning `shuttle.tenting` off as the way out.
- D7, runner and deps seams. Held.

**Findings**

1. **MEDIUM, design. D3 apt route: candidates are queried before `apt-get update`.**
   - On a fresh cloud or container image whose `/var/lib/apt/lists` is empty, every package reads as having no candidate. All of them get reported as not installable, and nothing installs.
   - The step order is: ask for candidates (D3), then `sudo apt-get update`, then install. So the candidate query never sees the lists the update would fetch.
   - Fix: run the update first, then query candidates.
   - Evidence: decision-record.md:56-58.

2. **MEDIUM, design. D3/D4 command route: the exact commands are left to Plan, and the downloader is not an item.**
   - Neither the uv nor the rustup command is spelled out (D4:83; Constraints:132 give only URLs).
   - The vendor scripts are fetched with `curl … | sh`. Ubuntu 24.04 desktop does not ship curl by default, and no row or lym item names curl or wget, so the first install command fails on a fresh desktop.
   - rustup's script prompts unless it gets `-y`.
   - D4 names `cargo` and `rustfmt` both "through rustup's installer". Each `install` entry runs its own command, so either rustup's script runs twice or `rustfmt` has no stated command (rustfmt comes with rustup's default profile).
   - The runner's need for a shell (`sh -c`) to run a pipeline is not stated either.
   - Evidence: decision-record.md:62-63, 83, 132; Rust row's `formatter: rustfmt` on branch `lang-rust-row`.

3. **MEDIUM, design. D3 `PATH` extension covers only programs "installed before it", not ones found only in their `bin_dir`.**
   - Case: run 1 installs rustup's cargo, then `cargo install cargo-nextest` fails (network). The operator re-runs in the same shell.
   - Run 2 finds cargo only in `~/.cargo/bin`. It counts as present, so it is not installed this run, so its `bin_dir` is not added to `PATH`.
   - The nextest install then fails with cargo not found. The new-shell hint invites exactly this re-run.
   - Fix: extend `PATH` by the `bin_dir` of every earlier program in table order that was found there or installed there.
   - Evidence: decision-record.md:63, 67-68.

4. **MEDIUM, design. D6 Claude item on a new machine: an empty registry means no Claude check at all, and `claude` itself is never checked.**
   - Case: a fresh machine has no `~/.claude-account&lt;n&gt;` directories. `seedNumbers` yields none and `RegisteredAccounts` returns an empty list, so the report says nothing about Claude.
   - Yet `docs/getting-started.md` lists "Claude Code, logged in" as the first need. Neither Scope In nor Out mentions the `claude` program.
   - The Goal's "finds what this machine lacks for lym" is missed in the very case the verb exists for.
   - Evidence: accountregistry.go:131-160, 302-318; getting-started.md (What you need); decision-record.md:14, 109-110.

5. **LOW, design. D3: a below-floor git or tmux joining the apt list cannot raise it.**
   - On noble the candidates are the floors themselves (git 2.43, tmux 3.4).
   - On an older release (22.04's git 2.34) the candidate is below the floor too. `apt-get install` is then a no-op, and the re-check fails again after the operator agreed to an install.
   - Fix: compare the candidate's version with the floor first, and report an item no candidate can fix instead of installing.
   - Evidence: decision-record.md:59; toolfloor.go:14-16; toolfloor/doc.go (floors are Ubuntu 24.04's).

6. **MEDIUM, design. D4 typescript row: apt `nodejs` 18 gives a node the farm refuses.**
   - Constraints give typescript apt `nodejs` 18 with npm.
   - `docs/typescript-hub.md:272-274` says a system node under `/usr` is no toolchain a farm can be sent. So a farm-enabled TypeScript hub set up by this verb keeps every tier on this machine, and the record is silent about it.
   - This applies the same reasoning that gave Go no route. Node 18 is also past its upstream end of life.
   - Evidence: decision-record.md:129, 78; typescript-hub.md:269-275.

7. **MEDIUM, design. D4 dotnet row: apt `dotnet-sdk-8.0` meets the same problem that gave Go no route.**
   - A hub's `global.json` picks the SDK (`internal/farmlisten/provision.go:63`, `language.go:210`).
   - A hub pinning SDK 9 or 10 fails with apt's 8.0, just as an apt Go older than `go.mod` fails the gate.
   - The record gives dotnet the apt route with no such check.
   - Evidence: decision-record.md:78, 129; farmlisten/provision.go:63.

8. **LOW, design. D5: a `gate.farm.toolchains` entry that names no row is not handled.**
   - The gate config load checks toolchains only for duplicates, not against the rows. So such a hub's config loads, and D5's "each row `gate.farm.toolchains` names" has no row to read.
   - The record says nothing on whether that is a warning, an item or silently skipped.
   - Evidence: gateslot/config.go:521-525; decision-record.md:91.

9. **LOW, design. D6 asks for a new login-status member, but the data is already there.**
   - `RegisteredAccounts` already returns `LoggedIn` per account, judged by the launch's login check.
   - `machinecli` already reaches it through `shuttleengines.AccountKeeper`. So the new member duplicates an existing seam.
   - Evidence: accountregistry.go:302-318; machinecli/cli.go:143-157; decision-record.md:109.

**Tool calls**
- Bash: `primeOfHub` in `internal/machinecli/forget.go`, plus the git log and branch for the Rust row. My context had neither D5's prime resolution nor the incoming Rust row.
- Bash: `git show lang-rust-row:internal/langtable/languages.yaml`, the Rust row. Needed for the D4 Rust walk; it is not in HEAD.

I created no throwaway repository.
