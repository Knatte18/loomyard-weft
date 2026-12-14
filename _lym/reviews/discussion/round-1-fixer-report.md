---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "Commands are verbatim in D4, run through `sh -c` (D3), and `curl` is in lym's own list (D6), but rustfmt got its own command, `rustup component add rustfmt`, instead of sharing rustup-init with cargo. rustup-init over a toolchain installed earlier with a profile that lacks rustfmt would not add it, so every rerun would repeat a failing install (self-check, fix-proposal 3). With no two entries sharing a command, the proposed run-once rule and its acceptance row have no case and were not added. `curl` is an item only when a checked program has an install command, so a Go-only machine is not held non-zero for it."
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
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
---

# Round 1 fixer report — discussion

## Changes

All changes are in `_lym/discussion/decision-record.md` unless named otherwise.

- F1: D4 now gives each shipped row's block in its own bullet.
  go has no route.
  none has an empty list.
  dotnet has no route, with the docs link: the worktree's `global.json` picks the SDK, so apt's 8.0 serves only an 8.0 pin.
  python has `uv` alone, through its installer, and no `python3`.
  typescript has `node` and `npm` with no route, linking to the Node.js download page: a system node is no farm toolchain, and noble's 18 is past end of life.
  rust: see F2.
  D4 says the farm block's `system_packages`, such as `libunwind8` and `libicu-dev`, stay the farm machine's list.
  D3's rationale no longer says apt covers "most rows".
  The noble Constraint no longer lists `python3`, `nodejs`/`npm` or `dotnet-sdk-8.0`; the facts behind those three rows have Constraints of their own.
- F2 (fixed differently, see frontmatter): D4 writes the uv, rustup, `rustup component add rustfmt` and `cargo install --locked cargo-nextest` commands verbatim, with `bin_dir`s.
  D3 runs commands through `sh -c`.
  D6 adds `curl` to lym's own list, and the apt route runs before the command route.
- F3: D3 shows the update and the full install before the prompt, both with `-o DPkg::Lock::Timeout=120`.
  After the yes it updates, queries candidates on the fresh lists, and installs only the packages that have one.
  The acceptance "answer y" row follows the same order.
  D1 says the shown install is the most the verb may install.
- F4: Scope In and D6 add the `claude` program as a report-only item, with its docs link.
  An empty registry is a missing item that names `lym claude account register <n>` and then `lym claude login <n>`.
  The D6 acceptance bullet covers both cases.
- F5: D2's bound is rewritten.
  It says the apt route needs sudo's password and the command route runs only the shipped commands as the operator's user.
  The terminal test guards against an accidental call only.
  The bound names the pty routes the shell guard does not refuse (Python's `pty` where `deny_python` is false, `expect`, `unbuffer`, `ssh -t`).
  It also says the vendor scripts run at run time with no checksum and are outside the bound.
- F6: D1 has one presence rule for both checks: a program counts as present on `PATH` or in its `bin_dir`.
  D3 puts the `bin_dir` of every earlier program that is present in its `bin_dir`, or was installed this run, ahead of the inherited `PATH` entries.
  A new acceptance row: `cargo` present only in its `bin_dir`.
- F7: D5 and D1 make an unloadable hub exit non-zero, with its load error as the way forward; the acceptance criterion says so.
- F8: each tool fact now has a pin with its date, or is dropped.
  git and gh are pinned to the noble package pages.
  rustc and cargo 1.75 are pinned against cargo-nextest's Rust 1.91 and `--locked` (nexte.st).
  rustup's `.cargo/bin`, `CARGO_HOME`, the `default` profile carrying rustfmt, and `-y` (in the scripted example) are pinned to rust-lang.github.io/rustup.
  uv's directory order, `UV_INSTALL_DIR` and `UV_NO_MODIFY_PATH` are pinned to docs.astral.sh.
  nodejs 18.19.1 and npm 9.2.0 are pinned as two packages, and Node 18's end of life to endoflife.date.
  These facts were dropped because nothing confirmed them: uv having no noble package (the search page did not load), rustup's profile file edits, and which lock `DPkg::Lock::Timeout` covers.
  The record now relies on no lock wait: a lock still held fails the apt step, which D3 already handles.
  tmux 3.4 rests on `internal/toolfloor`'s floor; the record notes that the noble page did not load to confirm it.
- F9: D6 reads `RegisteredAccount.LoggedIn` through `shuttleengines.AccountKeeper`, as `registeredAccountNumbers` does.
  `support-log.md` Turn 3 is corrected.
- F10: D3 compares a floor item's apt candidate, by its upstream version, with `toolfloor.GitFloor`/`TmuxFloor`.
  A candidate below the floor is reported with the floor and docs link instead of installed.
  The acceptance row covers it.
- F11: D5 makes a `gate.farm.toolchains` name that is no row a warning naming the hub and the name.
- F12: D1 names the account registry's one-time seed beside githubclient's token cache.
- F13: D3 states, as a bound, that an installer directory moved by `UV_INSTALL_DIR`, `XDG_BIN_HOME`, `XDG_DATA_HOME` or `CARGO_HOME` reads as missing.
  A program that is still missing after a successful install is reported with those variables.
- F14: the survey acceptance criterion keeps its status `open`, and its outcome and index entry name gap 5 as acted on.

## Self-check

- fix-consistency, MEDIUM, D1 "exact commands" against the apt install that the candidate check shrinks: fixed (D1 and D3 say the shown install is the most it may install).
- fix-consistency, LOW, the ledger says "agents cannot install": fixed (support-log ledger).
- fix-consistency, LOW, Turn 3 bound-breaker 2 says "candidates queried first": fixed (support-log).
- fix-consistency, LOW, Turn 3 bound-breaker 7 relies on the lock timeout: fixed (support-log).
- fix-consistency, LOW, the ledger has no entries for the new no-route picks: fixed (three ledger entries added).
- fix-claims, MEDIUM, the noble Constraint dates tmux and build-essential, which nobody looked up: fixed (the date now covers only git and gh; tmux is cited as toolfloor's floor and marked unconfirmed). Merged with fix-consistency's matching note.
- fix-proposal, MEDIUM, the python bullet says `uv venv` gets a uv CPython, but it may pick the system python: fixed (claim dropped; the CPython stays the hub's own setup step).
- fix-proposal, MEDIUM, the below-floor candidate comparison has no owner: fixed (D3 names the upstream-version comparison against `toolfloor.GitFloor`/`TmuxFloor`).
- fix-proposal, MEDIUM, rustup-init over an existing minimal toolchain does not add rustfmt: fixed (rustfmt has its own `rustup component add rustfmt` entry).
- fix-proposal, LOW, `curl` holds a Go-only machine non-zero: fixed (`curl` is an item only when a checked program has an install command).
- fix-proposal, LOW, a program found only in its `bin_dir` exits 0 while the gate's `PATH` lacks that directory: fixed (stated as a bound in D1).
- fix-way-forward, MEDIUM, apt's old cargo on `PATH` makes the cargo-nextest install fail with no way forward: fixed (bin_dirs go ahead of the inherited `PATH`; a failed command names its program's docs link, and cargo-nextest's link names the Rust it needs).
- fix-way-forward, LOW, lym's own items have no docs link to report: fixed (D6 gives each a docs link).
- fix-way-forward, LOW, a moved installer directory loops on rerun with no hint: fixed (a program still missing after a successful install is reported with the directory variables).

## Disputed

None.

## Deferred

None.

## Rulings

None.
