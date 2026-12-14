---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    carries: F2
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:125
    summary: "The command route's commands still fail where the record says they succeed: on a machine whose cargo is noble's apt cargo 1.75 on PATH, D1's presence rule reads cargo present, so rustup-init never runs, `rustup component add rustfmt` finds no rustup and `cargo install --locked cargo-nextest` runs on a cargo the Constraints say cannot build it, on every rerun; and each `curl ... | sh` command run through `sh -c` (dash, no pipefail) exits 0 when the download fails or curl is absent after a failed apt step, so D3 reports the program as moved by an installer directory variable instead of a failed download"
    fix: "In D4's rust bullet, make the row's first entry `rustup`, carrying today's rustup-init command and `bin_dir` `.cargo/bin`, in place of the `cargo` entry; keep `rustfmt` and `cargo-nextest` after it in that order. Then a machine with apt's cargo reads rustup missing, rustup-init runs, and D3's PATH rule puts `.cargo/bin` ahead of `/usr/bin` for the rustfmt and cargo-nextest commands. Change D3's PATH sentence to name rustup's `.cargo/bin` rather than `cargo`, and change the install-flow acceptance row to `rustup` present only in its bin_dir; add a row: apt's cargo on PATH and no rustup, rustup-init run, then cargo-nextest run with `.cargo/bin` first on PATH. Unverified (no rustup on the reviewing machine): rustup-init writes a `rustfmt` proxy into `.cargo/bin` whatever the profile, so a `rustfmt` item judged by a file in its bin_dir would read present on a toolchain that lacks the component and its command would never run; if so, state in D4 that the rustfmt command runs whenever the rust row is checked, as `rustup component add` is a no-op for an installed component, or judge rustfmt by running `rustfmt --version` through the runner. In D3, replace `sh -c` with `bash -o pipefail -c`, so a failed download fails the command (dash has no pipefail; Ubuntu's base install carries bash), and keep the D4 commands as they are. Replace D3's sentence that blames the installer directory variables with: a program still missing after its command exited 0 is reported with the command's output and the bound's directory variables. Add a failed-download row (the fake runner's download fails) to the install-flow acceptance criterion: the program is marked failed, naming its command and docs link."
  - id: F2
    severity: MEDIUM
    class: design
    carries: F1
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:112
    summary: "D4 gives go, dotnet, node and npm no route because the programs apt offers are no toolchain the hub accepts (an older go under GOTOOLCHAIN=local, an SDK other than the one global.json names, a system node under /usr), yet D1's presence rule reads exactly those programs as present on PATH, so the verb reports them met and can exit 0 on a machine whose gate or farm run then fails; no bound states that presence does not judge the toolchain"
    fix: "In D4, after the go, dotnet and typescript bullets, add one bound: an item with no route is judged present when its program is on PATH, which does not judge its version or kind; the item's line prints its docs link and the hub fact it must meet (the Go release the hub's go.mod names, run under GOTOOLCHAIN=local; the SDK the worktree's global.json names; an official Node.js distribution, not a node under /usr or /usr/local), whether present or missing. Add to the D6 bullet of the acceptance criteria, within the report test: a present no-route program's line carries its docs link and its hub fact."
  - id: F3
    severity: LOW
    class: design
    carries: F8
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:182
    summary: "The Constraints still record noble's tmux 3.4, which the apt route's floor judgement rests on, as a fact the lookup did not confirm, although internal/toolfloor/doc.go pins it"
    fix: "In the first Constraints bullet, replace the clause that the lookup of packages.ubuntu.com/noble/tmux did not load to confirm with the pin: `internal/toolfloor/doc.go` states GitFloor 2.43.0 and TmuxFloor 3.4 are the versions Ubuntu 24.04 ships."
prior:
  - id: F1
    status: open
  - id: F2
    status: open
    answer: "The rustfmt command of its own is accepted; what stays open is the cargo-nextest need the summary named, which the rust entries still do not meet on a machine with apt's cargo, and the piped commands' failure status. Carried as F1."
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: open
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
---

### [MEDIUM] The rust and piped install commands fail where the record expects them to succeed

**Location:** `_lym/discussion/decision-record.md:125` (D4 rust), with D1 at :34 and D3 at :83-89.

**Issue:** Four lenses reached the apt-cargo case independently.
Noble's `cargo` is 1.75 (Constraints :189), on `PATH` under `/usr/bin`.
D1 counts a program on `PATH` as present, so the rust row's `cargo` entry never runs rustup-init, and D3's `PATH` extension adds no `.cargo/bin`, since cargo is neither in its `bin_dir` nor installed this run.
`rustup component add rustfmt` then fails for want of rustup, and `cargo install --locked cargo-nextest` runs on cargo 1.75, which the Constraints say cannot build it.
Both repeat on every run, and D3's sentence that rustup's cargo, not an older one on `PATH`, serves the cargo-nextest install does not hold.
Separately, the walkthrough lens observed `sh -c 'missing-downloader ... | sh'` exit 0 under this machine's dash: a pipeline's status is its last command's, so the uv and rustup commands read as succeeded after a failed download, and after D3's failed apt step leaves curl absent.
D3 then reports the program as moved by an installer directory variable, the wrong way forward.

### [MEDIUM] Programs with no route read present when the hub cannot use them

**Location:** `_lym/discussion/decision-record.md:112` (D4 go, dotnet, typescript), with D1 at :34.

**Issue:** The focus asks whether each row's route yields a toolchain the hub accepts.
For the rows D4 gives no route, the record's own reasons say which programs the hub rejects:
an older go under `GOTOOLCHAIN=local`, an SDK other than the one `global.json` names (`internal/farmlisten/language.go:210`), a system node under `/usr` (`docs/typescript-hub.md:273-274`).
D1 judges those items by `PATH` alone, so each of those programs reads present, and the verb can exit 0.
The fix states the bound and prints the hub fact beside the item, which keeps the verb free of a version judge the record did not design.

### [LOW] noble's tmux left unconfirmed beside a pin the repository holds

**Location:** `_lym/discussion/decision-record.md:182`.

**Issue:** D3 judges a floor item's apt candidate against `toolfloor.TmuxFloor`, so the apt route rests on noble's tmux meeting 3.4.
The Constraint says the lookup did not confirm it, though `internal/toolfloor/doc.go` states that 3.4 is the version Ubuntu 24.04 ships.

## Rejected

- bound-breaker 4, sudoers `NOPASSWD` voids D2's password claim: a new LOW finding, below this incremental round's BLOCKING-only bar for new findings.
- bound-breaker 5 and interactions F-b, Scope Out's claim that a C toolchain is present after building lym (no `import "C"` under `internal/` or `cmd/`): a new LOW finding, below the incremental bar.
- walkthrough 4, `curl` an item while every install-command program is already present: a new LOW finding, below the incremental bar.
- existing-paths 1, walkthrough 3 and bound-breaker 2: merged into F2.
- existing-paths 2, walkthrough 1 and 2, bound-breaker 1 and 3, interactions F-a: merged into F1.
- bound-breaker 6: merged into F3.
