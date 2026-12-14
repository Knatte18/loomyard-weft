```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out (F1–F7).

1. **MEDIUM** (F2): `probe_env: [RUSTUP_AUTO_INSTALL=0]` does not stop installs on older rustup.
   - Changed text: the `rustfmt` entry in `languages.yaml`, the `probe_env` bullet in `docs/languages.md` ("so that its probe installs no toolchain"), and the matching sentence in `_lym/landing/summary.md`.
   - The variable arrived in rustup 1.28.1, and rustup before 1.28.0 auto-installs with no such switch.
   - From memory, not checked here: Ubuntu 24.04's apt `rustup` is 1.26. Its `rustfmt` proxy is what `programItem` probes when PATH holds it and `~/.cargo/bin` has no copy. Run where a `rust-toolchain.toml` names a missing toolchain, it still installs.
   - Running the probe with `cmd.Dir` set to the home directory would hold on any rustup version. Otherwise, narrow the two sentences to 1.28.1 and later.

2. **LOW** (F2): on new rustup, an installed `rustfmt` can now read `missing` depending on the current directory.
   - Case: run `lym machine setup` inside a checkout whose `rust-toolchain.toml` names an uninstalled toolchain. The proxy exits non-zero and the item reads `missing` with fix `run rustup component add rustfmt`.
   - The detail holds only the exit status, because `RunProbe` drops stderr, so nothing points at the toolchain file.
   - The same `cmd.Dir` change removes this.

3. **LOW** (F1): `WaitDelay` also fails a probe that exited 0.
   - If the program exits successfully but a descendant still holds stdout after `probeWaitDelay`, `cmd.Output` returns `exec.ErrWaitDelay` and `RunProbe` returns an error, so the item reads `missing`.
   - The `Probe` doc in `machine.go` says a found program "whose probe exits non-zero is missing".
   - No shipped probe (`tmux -V`, `rustfmt --version`) is expected to leave such a descendant.

No finding on F3 to F7. The F7 trailer matches the repository's convention of naming the entry that forbids the way the decision asked for.

Calls made:
- One `Bash` grep: the `Pattern-Departure` trailer definition and the account registry's error paths, neither of which was in my context.
