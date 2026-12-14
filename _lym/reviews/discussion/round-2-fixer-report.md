---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Round 2 fixer-report

## Changes

- F1 (fixed): every change is in `_lym/discussion/decision-record.md`.
  - D4's rust row now opens with `rustup`, carrying the rustup-init command and `bin_dir` `.cargo/bin`, ahead of `rustfmt` and `cargo-nextest`.
    The row states why it names `rustup` and not `cargo`.
  - The review offered two ways to handle the rustfmt proxy, which it marked unverified.
    I took the second: a `machine` entry may name a `probe`, and the `rustfmt` entry names `--version`.
    D1's presence rule now requires the probe to exit 0, and D4 says which copy the probe runs.
    The first way, running the rustfmt command on every check, would put a prompt on every run of a machine that is already set up.
  - I could not verify the proxy facts: this machine has no rustup.
    The rustup Constraint now marks them unverified, along with `-y` passing rustup-init's check for an existing Rust.
  - D3 now runs commands through `bash -o pipefail -c` and says why.
    Its `PATH` sentence names rustup's `.cargo/bin`.
    Its still-missing sentence now reports the command's output and the bound's directory variables.
  - The install-flow criterion now has the `rustup`-in-`bin_dir` row, the apt-cargo-and-no-rustup row, a failed-download row and a rustfmt-probe row.
- F2 (fixed): a no-route entry now names `requires`, the hub fact it must meet, and its line prints that fact beside the docs link.
  The parser refuses a no-route entry that has no `requires`, and the D4 parser criterion lists that case.
  A Bound after D4's row list states that presence on `PATH` does not judge version or kind, and names each row's fact.
  The D6 report criterion now checks a present no-route program's line.
- F3 (fixed): the first Constraints bullet now cites `internal/toolfloor/doc.go` for TmuxFloor 3.4 instead of the lookup that did not load.
- `_lym/discussion/support-log.md`: a Round 2 entry under Review rounds and a ledger line for the rustfmt probe pick.

## Self-check

- fix-consistency, LOW: the go, dotnet and typescript bullets still said "only its docs". Fixed: each now names `requires` too.
- fix-consistency, LOW: the Bound's "an item with no route" also covered D6's `claude`. Fixed: it now reads "a table entry with no route".
- fix-claims: no findings.
- fix-proposal, MEDIUM: an apt `rustup` found outside its `bin_dir` meant `.cargo/bin` was never added to `PATH`. Fixed:
  D3 now leads `PATH` with the `bin_dir` of every earlier `install` entry whether or not that directory exists.
  A new Bound states that such a `rustup` is not replaced and that its toolchain's `cargo` is not judged.
- fix-proposal, MEDIUM: the probe did not say which copy it runs. Fixed: the copy in the `bin_dir` when one is there, else the one on `PATH`.
- fix-proposal, MEDIUM: the failed-download row could not catch a return to `sh -c`. Fixed: a new install-flow row asserts every command reaches the runner as `bash -o pipefail -c`.
- fix-way-forward: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
