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
  - id: F8
    disposition: fixed
---

## Changes

Each commit passed `lym gate test --guards` on the Go packages it changed.
The PowerShell changes were not run on a Windows host.

- F1, F8 (`b97753b32`): `Update-Playing` records the program as told before it tries the report,
  so a failed or skipped report waits for the next minute.
  The comment on `farmGamingFunctions` says that, and when the first clearing happens.
- F2 (`b28a12fa4`): `RunPeerService` neither kicks discovery nor resets the server keeper
  when the gaming report is the record's only change.
- F3 (`21ba222ae`): `runGaming` refuses a change on a machine with no farm role.
  Red-check: with the refusal disabled, `TestPeerVerbs`'s gaming subtest failed, since the verb exited 0.
- F4 (`8397ef062`): `farmWatchCommand` reads the gaming state only while the farm serves.
- F5, F6 (`bbf5f35f1`): the docs and the verb's help say that a list naming an unknown CPU is not applied
  and where the cause is logged, and the three descriptions of the farm view name the gaming line.
- F7 (`8846e2417`, `f9166f7de`): `Leave`'s comment, the `leave` help and the package doc name the settings a leave keeps.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW (the `leave` help and `internal/peercli/doc.go` did not name the kept settings):
  fixed as proposed, in `f9166f7de`.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
