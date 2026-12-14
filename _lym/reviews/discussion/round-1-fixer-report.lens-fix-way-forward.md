```yaml
lens: fix-way-forward
outcome: reported
```

Task: check that every way forward the fix introduced can be carried out from the state it names, and makes progress.

**[MEDIUM] Decision record, D3 command route and D4 rust row: `cargo install --locked cargo-nextest` fails predictably when noble's apt `cargo` is the `cargo` on `PATH`.**
- Under the new presence rule, an apt-installed `/usr/bin/cargo` counts as present, so the rustup command is not run for `cargo`.
- The fix's own Constraint then rules out the next step: noble's `rustc` and `cargo` are 1.75, cargo-nextest needs Rust 1.91 or later, so apt's cargo cannot install it.
- The rustup command can still run because `rustfmt` is missing. Even then, D3 says `PATH` is "extended by the `bin_dir`" without saying whether that bin_dir goes before or after the existing entries. If it goes after, `/usr/bin/cargo` still wins and the install fails the same way.
- In both cases the result names only the failing command. The operator is never told that the cause is the cargo below 1.91 on `PATH`, so the way forward leads nowhere and the next run fails the same way.
- Evidence: D3 says "each with `PATH` extended by the `bin_dir`…"; the Constraint says "so apt's cargo cannot install it"; D1 says "A program is present when it is found on `PATH` or in its `bin_dir`".
- Closing it means stating that an extended `PATH` puts the bin_dirs before the inherited entries, and giving a way forward for a cargo that is too old (for example a floor on `cargo`, or a hint attached to the cargo-nextest failure).

**[LOW] D3 floor rule (F10) and the no-candidate rule: the report names a "docs link" that lym's own items do not have.**
- D3 reports a git or tmux whose apt candidate is below the floor "with its floor and docs link", and a package without a candidate "with its name and docs link".
- But D6's own list (git, tmux, `cc`/`build-essential`, `gh`, `curl`) gives no docs link. Only table entries carry `docs`, which D4 requires.
- So the report for these items has no link to print. Either D6 gives each of lym's own items a docs link, or D3 drops the link for them.

**[LOW] D3 bound for a moved installer directory: the way forward loops on re-run.**
- With `CARGO_HOME`, `UV_INSTALL_DIR` or `XDG_BIN_HOME` pointing elsewhere and that directory not on the current `PATH`, the program reads as missing.
- Each run then offers the same install again, which succeeds and still reads as missing.
- The report gives no hint that the directory was moved, so a re-run in the same shell makes no progress. The bound is stated in the record, but the report line the operator sees does not mention it.

Checked and fine:
- The empty-registry way forward, `lym claude account register <n>` then `lym claude login <n>`, works: register creates `~/.claude-account<n>` when it is absent, and login takes a number.
- The unloadable-hub exit, the toolchains warning, the new acceptance rows (cargo only in its bin_dir, a shared command run once) and the docs-only dotnet and typescript items can all be reached.

No throwaway repositories were created.

Tool calls:
- Read `internal/claudecli/machine.go`, lines 48–110 and 150–200, for the `register` and `login` verbs' arguments and preconditions. My context held only the grep hits for those verbs.
