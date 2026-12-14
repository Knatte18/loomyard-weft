---
round: 1
ledger:
  - key: probe-wait-unbounded-by-descendant-pipe
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: rustfmt-probe-may-install-toolchain
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: token-item-wrong-way-forward-in-tent
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: unreadable-account-registry-no-way-forward
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: shipped-table-pin-skips-missing-row
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: toolfloor-doc-stale-callers
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: git-version-read-departure-no-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, with seven findings: three MEDIUM and four LOW.

- The three gating ones are in `internal/machinesetup`.
  The probe runner sets no `WaitDelay`.
  The rustfmt probe goes through rustup's proxy, which may install a toolchain (unverified on this machine).
  The token item offers `gh auth login` for a refusal whose owner says to use a host shell.
- Only the rustfmt fix changes a contract: it adds a probe environment to the machine table and widens the runner's signature.
- The four LOW ones cover the account registry refusal, the shipped-table pin, the `internal/toolfloor` package doc and a missing `Pattern-Departure:` trailer.
