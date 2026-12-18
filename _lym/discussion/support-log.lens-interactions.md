```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of decisions that act on the same state, then each acceptance criterion and constraint against the decisions it touches.

Pairs checked:
- D2 × D4 (nested start writes to the agent cache): held. A nested grant can name a path inside the outer place, and the agent cache is a host bind there.
- D2 × D10 (required layers vs nested): held. tenter counts `namespaces` as provided for a nested start.
- D2 × D11 (nested dir under the outer `/tmp`): held. The nested dir counts against the outer `/tmp` size.
- D2 × D8 (nested git with no global config): held. The nested start reads the outer private home, which has no `.gitconfig`.
- D3 × D5, Go (missing default `file://` proxy dir): held. `GOPROXY` falls back to the next entry on not-found.
- D3 × D5, NuGet (missing default fallback folder): **broken**, see F1.
- D4 × D5 (per-hub cache vs the variables pointing into it): held. The check start covers the value, and the variables derive from it.
- D4 × D9 (cold restore measured with an empty agent cache): held. The Go case understates, see F4.
- D5 × D1 (`env.set` move vs the policy-equality test): **gap**, see F2.
- D5 × D6, Rust (`CARGO_HOME` moved vs `exec` on `~/.cargo/bin`): partly broken, see F3.
- D5 × the Constraint that the policy keeps the variables lym sets: **gap**, see F5.
- D6 × D2 (PATH rewrite in the outer start, inherited by the nested one): held.
- D6 × D11 (toolchain binds beneath the private home): held.
- D6 × D3 (npmrc probe on literal toolchain paths): held.
- D7 × D11 (`except` refused at or beneath a place): held, since `/etc` is no place.
- D10 × `internal/tenting/missinglayer.go`: held. The notes name the second refusal line.
- D12 × the acceptance criteria: held.
- Acceptance criteria × decisions: each D-id is covered. D2's tier-2 criterion depends on D1's release, which the open risks name.

Findings:

F1 — MEDIUM — D3 × D5 (C#): NuGet refuses a missing fallback folder, so D3's "works without that host cache" does not hold for C#.
- D5 sets `NUGET_FALLBACK_PACKAGES` to the literal `~/.nuget/packages`, and D3 says a machine without the default path works without that cache.
- NuGet fails a restore when a fallback folder is missing. The SDK on Neve has the resource name `FallbackFolderNotFound` in `NuGet.Packaging.dll` (10.0.116); I did not run a restore.
- So a machine with a moved or absent NuGet cache fails every tented restore.
- Fix: set the variable only when the folder exists at the start, or have lym create the directory.

F2 — MEDIUM — D1 × D5/D2: D1's list of changes that must land in tenter's fixture first leaves some out.
- It omits D5's removal of `GOCACHE`, `GOMODCACHE` and `GOPROXY` from `env.set`.
- It omits the new `env.keep` entries for the cache variables.
- It omits D2's removal of the `tmpdir` placeholder.
- It omits the new `${agent_cache}` placeholder, which tenter's own escape tests must then `--set`.
- `internal/tenting/agentpolicy_test.go` fails on any of these, so the list has to be complete.

F3 — LOW — D5 × D6 (Rust): moving `CARGO_HOME` to the agent cache can strand cargo's installed subcommands.
- cargo looks for `cargo-<cmd>` subcommands under `$CARGO_HOME/bin`.
- D6 grants `~/.cargo/bin` as a toolchain, but with `CARGO_HOME` moved, subcommands installed there are found only through `PATH`.
- rustup's own reads of `CARGO_HOME` are unexamined.
- This is untried, as the auto-mode assumptions already admit; name it as a risk.

F4 — LOW — D9 × D5 (Go): the "cold restore" for a Go sandbox hub reads modules from the host's file proxy first.
- It sends almost nothing upstream unless the host cache lacks modules.
- So the Go figure is no upper bound unless measured with the host proxy missing.

F5 — LOW — D5 × the Constraints on `env.set`: the record does not say that the policy's `env.keep` must list every language's cache variables.
- The Constraint says per-hub values reach the start as variables "lym sets and the policy keeps".
- tenter passes only the kept variables, so `env.keep` becomes one list naming every language row's variables.
- That list repeats the language rows' variable names, which sits uneasily with `PATTERN-language-table`'s rule that per-language behaviour lives only in the rows. The record should state this.

Tool calls:
1. Listed the .NET SDK on Neve and grepped `NuGet.Commands.dll` for the missing-fallback-folder message, to check F1; my context had no NuGet behaviour for a missing fallback folder. No match.
2. Grepped the NuGet DLLs for fallback-folder resource names, which found `FallbackFolderNotFound`; the first search had not found it.
