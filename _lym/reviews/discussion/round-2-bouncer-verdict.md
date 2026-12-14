---
verdict: CONTINUE
rationale: "No BLOCKING in round 2, but two MEDIUM design findings (F1, F2) sit on keys raised in round 1 and still open, so neither is a new key that may be carried into Open risks; both fixes change the design and need a fresh review."
---
Round 2 has 3 findings: 0 BLOCKING, 2 MEDIUM, 1 LOW, all `design`. Round 1 had 14, with 2 BLOCKING and 6 MEDIUM.

- F1 maps to `command-route-commands-and-prerequisites`. With apt's cargo on PATH, rustup-init never runs, so the rustfmt and cargo-nextest commands still fail. A failed download in a `curl ... | sh` command also exits 0.
- F2 maps to `language-rows-machine-block-undecided`. An item with no install route reads present from PATH alone, even when the hub cannot use that program.
- F3 maps to `unpinned-package-and-installer-facts`. It is LOW and does not gate.

**A mismatch in the records.** The round-1 ledger records the keys of F1 and F2 as `resolved`, so the facts' list of keys open in an earlier round omits both. The round-2 review holds both prior findings open (`carries: F2` and `carries: F1`). Read by the list alone, the rule would give `CONVERGED`. I rule `CONTINUE` because both keys were first raised in round 1 and are reopened here. Convergence with an unfixed MEDIUM design finding is allowed only for a key first raised in the closing round.

No finding cites a `PATTERN.md` entry. The review has no `## Focus departures` section. I relabelled no class or severity.
