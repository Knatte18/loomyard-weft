---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- **F1** (commit `1409d3e9b`).
  `internal/farmserve/apt_integration_linux_test.go` now also runs the real `apt-get -s install lym-no-such-package` and compares its exit code and error lines with the `simulate-missing` recording.
  The test is renamed from `TestAptGetUpdateContract` to `TestAptGetContract`, since it no longer covers the update alone; the file header and doc comment say what it runs.
  In `_lym/landing/summary.md` the design decision "No `apt-get -s install` contract" is dropped, and the Tests section lists the simulated install and the `simulate-missing` recording.
  `lym loom validate-description` reports ok.
  The fact the review left unverified holds: on this host the run inside the namespace exits 100 with the recorded `E:` line.
  Red check at tier1: with the test installing `lym-other-package`, `TestAptGetContract` ran and failed on the cause comparison.
- **F2** (commit `1dde56b2d`).
  `finishProvision` in `internal/farmserve/connection.go` queues the waiting leases in a loop and closes `provisioned` only once none waits.
  The comments on `provisioned`, `waiting` and `requestLease` say so.
  No test added: the finding is no coverage gap, and no existing seam delivers a lease inside the window deterministically.

A last commit on top rewrites a wrapped sentence in the doc comment of `TestAptGetContract` as one sentence per line.
It changes no code.

The `farmserve` package passed at tier1 after the last change.

## Self-check

- fix-consistency, MEDIUM, readers' table lacks `simulate-missing` while the change description says every recorded answer: fixed.
  Row added to `TestAptReaders`.
  Red check at tier0: with `aptCause` reading stdout alone, the `simulate-missing` row ran and failed.
- fix-affected-set, MEDIUM, the same defect: fixed, merged with the line above.
- fix-code-correctness, LOW, the contract compares a message the host's locale may translate: fixed.
  The contract's runs set `LC_ALL=C`.
  Checked at tier1: with `LANGUAGE=de` in place of it the test failed on a German `E:` line, and with both it passed.
- fix-proposal, LOW, the same defect: fixed, merged with the line above.

The self-check changes are one commit, made after the F1 and F2 commits.

## Observed outside this round's change set

The installer runs `apt-get` with the server's own locale, while its held-lock marks and `E: ` prefix reader expect apt's text.
On a farm whose locale translates apt's messages, a held update lock may not be recognised and would then fail the install without a retry.
I did not check which of those marks apt translates, and I changed nothing: no finding of this round reaches it.

## Disputed

None.

## Deferred

None.

## Rulings

None.
