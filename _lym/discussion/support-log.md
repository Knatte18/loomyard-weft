# Support log — machine-setup-helper

## Interview

The session ran autonomously, so every pick below is a self-pick recorded in the question ledger.

### Turn 1 — Exploration

Three explore subagents read `internal/toolfloor`, the farm setup script, the language table, `internal/hubregistry`, the CLI tree and `docs/getting-started.md`.
Findings: only git and tmux are checked, and only when a verb needs them; the farm script installs by apt from the rows' `system_packages`; rows name programs only in their farm block, and the incoming Rust row has none; `lym machine` is the machine-wide group; tenter v0.5.0 exports its kernel checks.

### Turn 2 — Picks

Picks recorded as D1 to D7; see the ledger.

### Turn 3 — Lens review

Six forks returned reports; each is saved beside this log as `support-log.lens-<lens>.md`.

- bound-breaker 1 (BLOCKING, Go via apt fails the gate's `GOTOOLCHAIN=local`): fixed; Go gets no route, Constraint corrected, Go out of scope.
- bound-breaker 2 (one unknown apt package sinks the batch): fixed; candidates queried before the install, after `apt-get update` since round 1, D3.
- bound-breaker 3, walkthrough 2 (cargo-nextest install needs rustup's `cargo` off `PATH`): fixed; table order and `PATH` extended by `bin_dir`, D3 and D4.
- bound-breaker 4, walkthrough 1, existing-paths 2, interactions 3 (re-check misses a home-dir install): fixed; `bin_dir` lookup and new-shell hint, D3.
- bound-breaker 5 (no-terminal claim unpinned): fixed; observed `test -t` result and the shell guard rows cited in D2.
- bound-breaker 6 (which layer's `shuttle.tenting`): fixed; prime-only stated as a bound in D5.
- bound-breaker 7 (dpkg lock on first boot): fixed; `DPkg::Lock::Timeout` is passed, and since round 1 a lock still held fails the apt step, which D3 handles, D3 and Constraints.
- bound-breaker 8 (toolchains rows unpinned): fixed; template cited in D5.
- interactions 1 (below-floor git or tmux never installed): fixed; joins the apt list, D3.
- interactions 2 (token and login checks outside the runner seam): fixed; all judges are deps seams, D7.
- interactions 4 (failed sudo skips user installers): fixed; apt failure leaves the command route running, D3.
- interactions 5 (unloadable hub hides kernel items): fixed; the warning names what went unchecked, D5.
- interactions 6 ("four kinds" ambiguous): fixed; D6 names them.
- walkthrough 3, existing-paths 4 (no login-status member or exported token reader): fixed; the token reader named as new in D6.
  The login status already exists as `RegisteredAccount.LoggedIn`, read through `shuttleengines.AccountKeeper` (D6, round 1).
- walkthrough 4 (report-only items keep the exit non-zero): fixed; stated as intended with the way out, D1.
- walkthrough 5, existing-paths 3 (no machine-wide config-load precedent): fixed; the hub, prime, config dirs route named in D5.
- existing-paths 1 (required block breaks hand-written test tables): fixed; parser accepts a row without it, a shipped-table test requires it, D4.
- board-scope (Rust row ordering): fixed; Open risks states the likely order.
- leanness (Auto-mode assumptions repeat decisions): fixed; reduced to a pointer.
- leanness (PATTERN bullets in Constraints repeat rationales): fixed; pointer-only and duplicate bullets dropped.
- leanness (Scope Out repeats D6): fixed; reduced to a pointer.
- leanness (Goal provenance): rejected; one short sentence carries the operator's requirement the plan must meet.
- leanness (support log Turn 2 repeats decisions): fixed; reduced to a pointer.
- leanness (acceptance asks per-case tests): fixed; criteria are broad table tests.
- leanness (noble versions unpinned): fixed; packages.ubuntu.com for noble named.

## Rejected alternatives

- A check-only verb: the operator ruled it out on the entry.
- A `--yes` flag: it would let an agent's non-terminal call install system packages.
- Reusing the farm block's `programs`: the Rust row has no farm block, and a farm's run programs are not a machine's install list.
- Hard-coding per-language programs in Go: `PATTERN-language-table` keeps them in the row.
- Supporting dnf, pacman or brew: lym's floors are Ubuntu 24.04's and its farm setup uses apt.
- Running `gh auth login` or the Claude login from the verb: both are interactive logins their own verbs own, and `PATTERN-github-auth` keeps `gh` in `internal/githubclient`.
- A top-level `lym doctor`: the machine-wide verbs already sit under `lym machine`.
- Installing Go from apt or from a go.dev tarball: apt's is too old for the gate's `GOTOOLCHAIN=local`, and the right tarball version depends on each hub's `go.mod`; lym's own build already needs Go here.
- A required `machine` block enforced by the parser: it breaks every hand-written test table.

## Review rounds

### Round 2

- F1 (apt's cargo hides rustup; piped commands exit 0 on a failed download): fixed; the rust row's first entry is `rustup`, commands run under `bash -o pipefail -c`,
  `rustfmt` judged by a `probe`, new install-flow rows, D3 and D4.
- F2 (no-route programs read present when the hub cannot use them): fixed; a `requires` hub fact on each no-route entry and a bound in D4.
- F3 (noble's tmux unconfirmed): fixed; the Constraint cites `internal/toolfloor/doc.go`.

## Question ledger

- Resolved (auto-pick): verb name and group — `lym machine setup`, beside the group's machine-wide verbs.
- Resolved (auto-pick): install gate — terminal plus typed yes, no skip flag, so an agent's accidental call installs nothing; D2 states what it does not keep out.
- Resolved (auto-pick): package manager — apt only, matching the Ubuntu 24.04 floors.
- Resolved (auto-pick): non-apt programs — run a row's shipped user-level installer after the same confirm.
- Resolved (auto-pick): where programs live — a new `machine` block on every shipped row, required by a shipped-table test.
- Resolved (auto-pick): logins and kernel — reported with their way forward, never run or changed.
- Resolved (auto-pick): `gate.farm.toolchains` rows count for this machine.
- Resolved (auto-pick): Go gets no install route; its item names the docs.
- Resolved (auto-pick): dotnet, node and npm get no install route; their items name the docs (round 1, D4).
- Resolved (auto-pick): the python row names uv alone through its installer, not `python3` (round 1, D4).
- Resolved (auto-pick): `curl` joins lym's own list, needed only when a checked program has an install command (round 1, D6).
- Resolved (auto-pick): report-only items count toward the non-zero exit.
- Resolved (auto-pick): `rustfmt` is judged by a `probe` run, not by its rustup proxy's file, rather than running its command on every check (round 2, D4).
