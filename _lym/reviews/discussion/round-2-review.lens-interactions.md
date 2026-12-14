```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens on the round-2 discussion record, covering pairs of decisions over shared state and the acceptance criteria and constraints against those decisions.

**Pairs checked:**
- D1 presence rule (`PATH` or `bin_dir`) × D3 command route and D4 rust entries: **broken** (F-a).
- D1 first check and re-check × D3 floor candidate and re-judging: held.
- D1 commands shown before the prompt × D3 update, then candidate query, then install: held, because the shown install is "the most it may install".
- D1 exit code × D6 report-only items: held.
- D1 exit code × D6 `curl` condition: held. `curl` can hold the exit non-zero when every install-command program is already present, but D1 states that items count toward the exit.
- D1 writes × D6 token cache and account seed: held.
- D1 `--language` × D5 rows from hubs × D6 `curl` condition: held.
- D2 no-terminal path × D3 candidate query, which runs only after yes: held.
- D2 bound × D3 command route without `sudo`: held, and D2 states it.
- D3 failed apt step × D6 `curl` delivered by apt: held. The command route then fails per command and is reported.
- D3 no `apt-get` × D6 `curl`: held, reported and not installed.
- D3 `PATH` extension × D4 rustfmt's `rustup component add`: held when cargo was installed this run or sits in `.cargo/bin`. Broken when cargo was found on `PATH` only (F-a).
- D4 no-route entries (go, dotnet, node, npm) × D1 `bin_dir` lookup: held. They have no `bin_dir`, so presence is `PATH` only.
- D5 unloadable hub × D6 kernel items × D1 exit: held.
- D5 prime-only tenting × D6 kernel condition: held, and stated as a bound.
- D6 judges × D7 seams: held.
- Scope Out ("a C toolchain are there already") × D6 `cc` with apt `build-essential`: **broken** (F-b).
- Install-flow acceptance criterion × D3 order: held. It has no row for a cargo found on `PATH` outside `bin_dir`, which is part of F-a.
- D4 acceptance criterion × D4 parser refusals: held.
- `DPkg::Lock::Timeout` constraint × D3 lock failure: held.
- The noble rustc/cargo 1.75 constraint × the D1/D3 presence rule: **broken** (F-a).

**Findings:**

**F-a. MEDIUM, design. `_lym/discussion/decision-record.md:34` (D1 presence rule), against D3:83-85 and D4:125-127.**
- Summary: The record's own presence rule undoes its rust route on a machine whose `cargo` comes from apt.
- What happens: D1 counts a program as present when it is found on `PATH`. Noble's apt `cargo` (1.75, Constraints:189-191) therefore reads as present, so rustup's install never runs. `rustfmt`'s `rustup component add rustfmt` then has no `rustup` on any `PATH`; D3 extends `PATH` only by a `bin_dir` the earlier program is present in. `cargo install --locked cargo-nextest` runs with apt's cargo 1.75, which the Constraint says cannot build it.
- Contradiction: D3's rationale ("rustup's `cargo`, not an older one on `PATH`, serves a later `cargo-nextest` install") holds only when rustup's cargo already exists.
- Fix: for an entry with an `install` command, judge presence in its `bin_dir`, or require the installer's own program. Also add an install-flow acceptance row for a cargo found on `PATH` outside `.cargo/bin`.
- Evidence: decision-record.md:34, :83-85, :125-127, :189-191.

**F-b. LOW, consistency. `_lym/discussion/decision-record.md:22` (Scope Out), against D6:148-149.**
- Summary: Scope Out says the machine already has a C toolchain because it built lym, but D6 checks `cc` and gives it an apt `build-essential` install route.
- Why the premise fails: lym's Go code holds no `import "C"`, so building lym does not put a C toolchain on the machine.
- Fix: drop "and a C toolchain" from Scope Out and state in D6 why lym needs `cc`.
- Evidence: decision-record.md:22, :148-149; the handler's `import "C"` grep over `internal/` and `cmd/` found no match.

Tool calls: none. No throwaway repository was created.
