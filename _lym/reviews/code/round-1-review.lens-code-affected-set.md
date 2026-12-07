```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches. Each change below lists what reads or describes it, and whether that is covered.

**Per change, the set found:**
- **`hubToolchain.anchorWayForward()` → `wayForward(worktree, build)`.** Implemented by every kind in `hubToolchains` (go, dotnet, uv, node). `language_test.go` checks every declared kind has an entry. No other caller exists. Covered.
- **New `UnreadToolchainCause` and `toolchainWayForward`.** Callers are `farmroute.go:182`, `pair.go:361`, `farm.go:147` and `farm.go:227`; the test is `TestUnreadToolchainCause`; `farmlisten/doc.go:33` describes it. Covered.
- **`State.ToolchainCause(..., build)`.** The one caller, `farmattempt.go:241`, is updated, the `worktreeTree.build` field is filled at `farmroute.go:386`, and `TestToolchainCause` is updated. Covered.
- **Way-forward clause removed from the uv and node read errors.** Readers of these errors:
  - `UnreadToolchainCause` callers: covered.
  - `farm.go:163` logs the error at Debug only: acceptable.
  - `farmattempt.go:522` builds the fallback "toolchain for the worktree is unknown: %v" with no way forward. `farmBar` now bars a cached read error first, so in practice this line is unreachable. NIT below.
  - `uvlock.go:65` `localCause` returns the read error bare. It is reached only when the read succeeds, since `farmBar` checks the toolchain first: covered.
- **`TestNodeDistRoot` dropped its way-forward assertion.** No commit carries a `Loosened-Check:` trailer, but the exact way forward is now asserted by the `NodeFromAnOfficialTarball` row of `TestUnreadToolchainCause` (`state_test.go:117`), and no looser. Not removed in the rubric's sense: covered.
- **`farmBar` now returns `(cause, printed)`.** Callers are `placeRun` and `TestFarmBar`. The `placeRun` doc comment is updated. Covered.
- **New pair output: the printed line, the `toolchain_unread` JSON key and the help text.** No reader of the envelope's keys exists in `internal` or `cmd`. Docs: `gate-farm.md:45-48` is updated, `python-hub.md:236` is added, and the pair summary at `docs/overview.md:1170` is unchanged. NIT below.
- **The new stay line printed whatever the host.** Docs: `gate-farm.md:48` and `python-hub.md:227`. Finding 1 below.
- **PATTERN rules:**
  - PATTERN-config-key-names: the docs name `gate.build` and `beam.gate_host` in full; the Go messages name "the hub's build step", not a key. Covered.
  - PATTERN-refusal-way-forward: every new cause names a way forward. Covered.
  - PATTERN-language-table: the way forward is chosen per declared toolchain kind through `hubLanguageOf`. Covered.
  - No declared PATTERN changes and no `Pattern-Departure:` trailers.
- **Commit message.** "printed whatever beam.gate_host says" repeats the doc claim in finding 1.

**Findings:**

1. **LOW, consistency, `docs/gate-farm.md:48` and `docs/python-hub.md:227`** (also the commit message of 426efe73b).
   The docs say the unread-toolchain line prints "whatever `beam.gate_host` says", but it is checked only in `farmBar`'s `BarNone` arm (`internal/gatecli/farmroute.go:180-183`).
   Every earlier bar returns first: `BarHostLocal` (`HostLocal: e.placeOn == beamsetting.GateHostLocal`, `farmroute.go:162`), and the farm-off, overlay, checkout and memory-cap bars among others.
   So a call whose `beam.gate_host` or `--host` is local never prints it.
   Evidence: `farmroute.go:158-183`.

2. **LOW, consistency, `internal/gatecli/pair.go:257` and the help text at `pair.go:220-222`, also `docs/gate-farm.md:46`.**
   The pair line and the docs say the hub's tier runs stay on this machine whenever the anchor's toolchain cannot be read.
   But `State.ToolchainCause` returns "" when the farm already holds the worktree's toolchain (`slices.Contains(s.Held, worktree)`, `internal/farmlisten/state.go:89-91`).
   A worktree that resolves a toolchain the farm holds still goes to the farm, so the claim is too strong.
   Evidence: `state.go:88-91` as the diff shows it.

3. **NIT, consistency, `internal/gatecli/farmattempt.go:522`.**
   The fallback "this machine's toolchain for the worktree is unknown: %v" still wraps the bare read error, which no longer carries a way forward.
   `farmBar` now bars that cached error first (`farmroute.go:181`, and `farmroute.go:386` passes the same `e.worktreeToolchain`), so the branch is unreachable. It stays as a stale path with no way forward.
   Evidence: `farmattempt.go:516-523`.

4. **NIT, consistency, `docs/overview.md:1170-1171`.**
   The summary of what `lym gate farm pair` does is unchanged and leaves out the new toolchain-unread line. `gate-farm.md` covers it, so this is optional.
   Evidence: `overview.md:1170-1171`.

No throwaway repositories created.

Tool calls:
- Searched docs, PATTERN and pattern/ for the changed outputs and phrases, and Go code for readers of the pair envelope keys: my context had no doc readers of them.
- Read `python-hub.md:205-220` and the stay and print rules in `gate-farm.md`: my context had only the diff hunks.
- Read the pair summary in `overview.md` and searched docs for print rules: to find a doc of pair or of stay-line printing outside the diff.
- Searched for `beam.gate_host` docs and leftover way-forward users: to check that no caller of the removed `anchorWayForward` or `nodeDistWayForward` remains.
- Found the `worktreeTree` builders and the attempt's toolchain-error handling (`farmattempt.go:516-523`): my context lacked this consumer of a read error that lost its way forward.
