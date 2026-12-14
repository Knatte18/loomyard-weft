```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged each reviewer proposal the fixer carried out.

Proposals challenged: F1 (the python, typescript and dotnet blocks), F2 (shipped commands, `curl` in lym's own list, one run for a shared command), F3 (update before the candidate query), F4, F5, F6 (one presence rule), F7, F9, F10 (below-floor candidate), F11, F12, F13, F14.

1. MEDIUM. D4's python bullet says the block names no `python3` because the hub's interpreter "which the preset's `uv venv` gets through uv".
   - **Case:** on a stock Ubuntu machine `/usr/bin/python3` is present and no uv-managed CPython is installed yet. Under uv's default `python-preference` (`managed`), `uv venv` uses a system interpreter it finds and only downloads a managed one when none is found.
   - **Result:** the `.venv` is built on the system Python, which `docs/python-hub.md` and `internal/farmlisten/provision.go` (CallerToolchain doc) say is no toolchain a farm can be sent.
   - **Fix:** after the uv install, the block also needs `uv python install`, or the claim must be dropped.
   - **Unverified:** uv's preference default is from memory; I did not fetch uv's docs this pass.

2. MEDIUM. D3: "when apt's candidate for it is itself below the floor, it is left out", with D6 naming `toolfloor.CheckGit`/`CheckTmux` as the floor judges.
   - **Gap:** those judges parse only `git --version` / `tmux -V` output (`internal/toolfloor/toolfloor.go:45`, `:53`). An apt candidate is a Debian version such as `1:2.43.0-1ubuntu7.4`, with an epoch and a revision, and no judge for it is named.
   - **Result:** the F10 proposal states a comparison that has no owner, and the plan would have to invent it. Name the judge: parse the Debian upstream version and compare it with `toolfloor.GitFloor`/`TmuxFloor`.

3. MEDIUM. D4's rust bullet: `cargo` and `rustfmt` through `sh.rustup.rs | sh -s -- -y --profile default`.
   - **Case:** rustup and the stable toolchain are already installed with the `minimal` profile, so `cargo` is present (F6 rule) and `rustfmt` is missing. The shared command runs rustup-init again.
   - **Result:** a profile applies when a toolchain is installed, so a toolchain that is already installed likely gains no `rustfmt`. The re-check then reports it missing, and every rerun repeats the same failing install.
   - **Fix:** a `rustfmt` entry of its own, through `rustup component add rustfmt` with `bin_dir` `.cargo/bin`, closes it.
   - **Unverified:** rustup-init's behaviour over an existing toolchain; there is no rustup on this machine.

4. LOW. D6 adds `curl` to lym's own list, and D1 makes every missing item hold the exit non-zero.
   - **Case:** a machine whose only hubs are Go hubs, whose row has no install command, and which has no `curl`.
   - **Result:** the verb exits non-zero for a tool nothing on that machine uses. lym itself does not need `curl`.
   - **Fix:** tying `curl` to "needed when any selected program has an `install` route" keeps the F2 ordering without the false failure.

5. LOW. D1 now counts a program found only in its `bin_dir` as present in the first check (F6).
   - **Case:** an earlier run's `uv` sits in `~/.local/bin`, and the hub's gate calls run with a `PATH` that lacks it.
   - **Result:** the verb exits 0 (only the hint is printed) while the gate cannot find `uv`. This was already true of the re-check, but the proposal extends it to a machine that was never touched this run.
   - **Fix:** state it as a bound, or keep the exit non-zero until the item is on `PATH`.

No throwaway repositories created.

Tool calls: one grep of `internal/toolfloor/*.go` for its exported judges, since my context did not show what input `CheckGit`/`CheckTmux` parse.
