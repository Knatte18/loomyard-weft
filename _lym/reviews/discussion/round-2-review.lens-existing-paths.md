```yaml
lens: existing-paths
outcome: reported
```

Existing-paths lens: tracing the existing code paths that read or write the state the record's decisions introduce or change.

Paths traced, per decision:

- D4, the new `machine` key in `languages.yaml`: `langtable.Parse` decodes with `KnownFields(true)` (`internal/langtable/langtable.go:672`), so the key needs parser fields, which D4 adds. The farm server and every consumer load the embedded file of their own build, so no older binary reads the new key. **Survives.**
- D4, the `none` row with `farm_from: go` and an empty machine list: no path reads the machine block through `farm_from`. **Survives.**
- D1/D4, a program on `PATH` read as present, checked against `farmlisten.CallerToolchain` and the toolchain kinds, which read the same `node`, `dotnet` and `go` on the `PATH` where the hub's gate calls run (`internal/farmlisten/provision.go:59-72`, `language.go:210`, `docs/typescript-hub.md:269-274`). **Breaks** (finding 1).
- D3/D1, rustup's `cargo` versus a `cargo` already on `PATH` from apt under `/usr/bin`. **Breaks** (finding 2).
- D1/D6, the one-time account registry seed: `RegisteredAccounts`, then `accountContext`, then `registeredAccounts`, which seeds once under the lock (`accountregistry.go:77-113`, `:307`). `shuttleengines.AccountKeeper` with empty `Dirs` returns the first engine that keeps accounts (`shuttleengines.go:151-158`). **Survives**, and D1 names the write.
- D6, githubclient's token cache: the cache is written only by `resolveToken`'s `gh auth token` path (`token.go:87-89`), the same as for any other caller. **Survives.**
- D6, the kernel judges: lym calls `CheckKernel` and `CheckLegacyTIOCSTI` nowhere in production today; only `testkit/lymbin` skips on `legacy_tiocsti`. No existing path conflicts. **Survives.**
- D5, `gate.farm.toolchains` read for this machine: `farmlisten.Provision.Extras` reads the same rows' toolchains on the gate's `PATH`. This is the same mismatch as finding 1, not a separate one.
- D5, `hubregistry.Live`: it already drops entries whose hub is gone (`entryGone`). **Survives.**

Findings:

1. MEDIUM, design, `_lym/discussion/decision-record.md:34` (D1 presence rule) and `:112-124` (D4 go, dotnet, typescript).
   - **Summary:** the verb reports a Go, .NET or Node toolchain as present when the program is on `PATH`. The existing toolchain reader refuses that same program, so the verb can exit 0 on a machine whose gate or farm run then fails:
     - a system `node` under `/usr`;
     - an apt `dotnet` without the SDK the worktree's `global.json` names;
     - a `go` older than `go.mod` under `GOTOOLCHAIN=local`.
   - **Evidence:**
     - `internal/farmlisten/provision.go:59-72`: the `CallerToolchain` doc says "A system node, a version manager's shim or a root not laid out as the official tarball fails the read", and that it honours `global.json`.
     - `internal/farmlisten/language.go:210`.
     - `docs/typescript-hub.md:273-274`.
     - D4's own reasons for giving these rows no route cite these very facts, but the record states no bound saying the presence check does not judge them.
   - **Fix:** either judge each hub row's item through `farmlisten.CallerToolchain` in the hub's prime, or state in D1 and D4 the bound that presence means "on `PATH`", not "a toolchain the hub's gate accepts", and name that way forward in the item's line.

2. MEDIUM, design, `_lym/discussion/decision-record.md:84-85` (D3) and `:125-127` (D4 rust).
   - **Summary:** on a machine with apt's `cargo` (1.75) in `/usr/bin` and no rustup, the PATH-or-`bin_dir` rule reads `cargo` as present, so rustup's install never runs and no `.cargo/bin` joins `PATH`. Two commands then fail on every run:
     - `rustup component add rustfmt` finds no `rustup`;
     - `cargo install --locked cargo-nextest` runs under cargo 1.75, which the record's own Constraint says cannot build it.
   - D3's promise that rustup's `cargo`, not an older one on `PATH`, serves `cargo-nextest` holds only when rustup's `cargo` exists.
   - **Evidence:** `decision-record.md:34`, `:84-85`, `:189-191`. Noble's `cargo` is 1.75 and cargo-nextest needs 1.91 or later.
   - **Fix:** judge the rust row's `cargo` as present only in its `bin_dir`, or give the rust entries a presence rule of `bin_dir` alone. Otherwise, state the bound and report a `cargo` outside `.cargo/bin` with rustup's docs link.

Tool calls:
1. Grepped `langtable.go` for `KnownFields`/`Parse`, the kernel-check callers, and `accountContext`: the manifest lacked the parser's strictness and any lym caller of tenter's kernel checks.
2. Grepped the `accountContext` callers, `seedNumbers`, and `shuttleengines.AccountKeeper`: the manifest lacked the seed path behind `RegisteredAccounts` and the keeper lookup with empty `Dirs`.

I created no throwaway repositories.
