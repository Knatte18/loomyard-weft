# Let lym machine setup install what is missing after a yes at a terminal

`lym machine setup` used to report what a machine lacks and leave every fix to the operator.
It now also installs what has a route, after one confirmation.
When an item is missing or below its floor and has a route, the verb shows the commands and asks `Install? [y/N]`.
On `y` or `yes` it runs them, checks every item again and reports that second check.

Two routes, in this order:

- **apt:** `sudo apt-get update`, a candidate query, then one `apt-get install` of every package with a candidate.
  A package without a candidate is left out and reported,
  and so is git or tmux when apt's candidate is below lym's floor.
  Without `apt-get`, these items are only reported.
- **Language table:** the shipped `install` command of each missing or below-floor program
  that a live hub or `--language` asks for runs as the operator through `bash -o pipefail -c`, in table order.
  `PATH` is led by the `bin_dir` of every earlier install entry, present or not,
  so a rustup-installed `cargo` serves the later commands ahead of a system copy.

A failed step is reported and the remaining route or command still runs.
The result gains `install_commands`, `install_skipped`, `installed` and `install_problems`.

`docs/getting-started.md` now tells the operator to run the verb,
and the harness-gap survey and its index entry mark gap 5 as acted on.
The survey stays open for the other gaps.

## Design decisions

- Installing needs stdin and stdout to be terminals and a typed yes; no flag skips the question.
  Without a terminal the verb lists the commands and installs nothing, so an agent can run it to diagnose.
- The terminal test guards against an accidental agent call only.
  An agent that builds a pty (Python's `pty`, `expect`, `unbuffer`, `ssh -t`) and answers `y` gets past it.
- Commands come only from lym's own list and the shipped language table, never from hub config or other input.
- The vendor install scripts are fetched at run time with no checksum.
- The verb looks for an installed program on `PATH` and in the installer's default directory.
  If `UV_INSTALL_DIR`, `XDG_BIN_HOME`, `XDG_DATA_HOME` or `CARGO_HOME` moved it elsewhere off `PATH`,
  it reads as missing, and the report names the variables that are set.

## To check by hand

- No install was run on a real machine; the flow's tests use a fake runner and terminal.
  Try `lym machine setup` in a terminal on a machine that lacks some items, including the `sudo` password prompt.
- On a machine without rustup, confirm that `rustup-init -y` proceeds beside an apt-installed Rust,
  and that the later `rustfmt` and `cargo-nextest` commands work.
  Confirm too that a `rustfmt` proxy whose component is not installed exits non-zero,
  since the verb relies on that to read `rustfmt` as missing.
- Confirm that the rewritten `lym machine setup` sentences in `docs/overview.md` match the behaviour,
  and that no other doc still says setup installs nothing.

## Merge danger

**Door:** two-way
**Blast radius:** machinesetup
