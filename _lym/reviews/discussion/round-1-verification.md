---
round: 1
entries:
  - key: language-rows-machine-block-undecided
    status: closed
    finding: F1
    reason: "No fix commit yet; the uncommitted _lym diff of decision-record.md states every row's block in D4 (go, none, dotnet, python, typescript, rust), relates them to the farm system_packages, corrects D3's rationale and drops the unused packages from the noble Constraint."
  - key: command-route-commands-and-prerequisites
    status: closed
    finding: F2
    reason: "No fix commit yet; the uncommitted _lym diff writes the commands and bin_dirs verbatim in D4, runs them through sh -c (D3), adds curl to lym's own list ahead of the command route (D6) and pins cargo-nextest's Rust 1.91 and --locked; rustfmt has its own command, so no two entries share one and a run-once rule has no case."
---
