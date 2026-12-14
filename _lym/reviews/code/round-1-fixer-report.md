---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Round 1 fixer report

## Changes

- **F1** — `RunProbe` sets `cmd.WaitDelay` to the new `probeWaitDelay` of one second.
- **F2** — `MachineProgram` gains `ProbeEnv` (`probe_env`), refused unless each entry is `NAME=value`.
  The `rustfmt` entry sets `RUSTUP_AUTO_INSTALL=0`, and `Deps.Run` and `RunProbe` take the environment.
  `docs/languages.md` describes the key.
  The fact the fix left unverified: the Rust blog's rustup 1.28.1 announcement, read through a web search summary,
  says auto-install is on by default and `RUSTUP_AUTO_INSTALL=0` turns it off.
  No rustup is on this machine, so the behaviour was not run.
- **F3** — `tokenItem` gives the login fix only for `githubclient.ErrTokenUnresolvable`; any other error reads refused with no fix.
- **F4** — an account registry error with no `way forward:` takes a fix naming the registry file.
- **F5** — the shipped-table pin fails on a row it cannot find.
- **F6** — the `toolfloor` package doc names no set of callers, in the line the finding named and in its unparseable-lines paragraph.
- **F7** — an empty commit carries the `Pattern-Departure: PATTERN-gitrepo-client-boundary` trailer.
- **Self-check follow-ups** — probes run in the root directory, a probe that exited 0 with its pipe still held is no failure,
  and the `Parse` and `Item.Fix` docs cover the new refusal and fix.
- `_lym/landing/summary.md` describes the new behaviour; `lym loom validate-description` passes.

Commits: F1–F5 in one, since their files chain; F6 and F7 on their own; the self-check follow-ups in one more.
The last `lym gate test --guards` call passed.

### Red checks

Each ran under `lym gate test --tier 0` with its code broken, failed, and passed again after the restore left `git diff` empty.

- `TestReport/ALanguageFlagAddsItsProgramsAndCurl`, with `programItem` passing no environment: `gamma-tool` read missing, "probed without its probe_env".
- `TestReport/ARefusedTokenCheckKeepsItsOwnWayForward`, with every token error taken as unresolvable: state `missing`, and the line held `gh auth login`.
- `TestParse_RefusesAMalformedTable/AProbeEnvEntryThatIsNoAssignment`, with the refusal disabled: `Parse() error = <nil>`.
- `TestShipped_MachineBlockOfEachRow`, with the `rust` row renamed: `Shipped().Lookup("rust") found no row`.

The self-check follow-ups in `RunProbe` have no test: each needs a real child process, and neither closes a coverage gap the review named.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, `Parse` doc omits the `probe_env` refusal: fixed.
- fix-code-consistency, LOW, `Item.Fix` doc omits the registry repair: fixed.
- fix-proposal, MEDIUM, `RUSTUP_AUTO_INSTALL=0` does not reach a rustup older than 1.28.1: fixed.
  Probes now run in the root directory, where no `rust-toolchain.toml` of the caller applies, and the docs bound the variable to 1.28.1 and later.
  A missing default toolchain or a `RUSTUP_TOOLCHAIN` in the caller's environment could still make such an old rustup install.
- fix-proposal, LOW, an installed `rustfmt` reads missing inside a checkout naming an uninstalled toolchain: fixed by the same change of directory.
- fix-proposal, LOW, `WaitDelay` fails a probe that exited 0: fixed; `RunProbe` accepts `exec.ErrWaitDelay`.

## Disputed

None.

## Deferred

None.

## Rulings

None.
