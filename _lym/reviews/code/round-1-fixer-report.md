---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed line named only the repository's name, but a hub with no GitHub origin shows its directory's name without the hub suffix (HubName, internal/hubregistry/repository.go), so the line says both and still names no other package's function."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed sentence said the answer is the directory's name, but HubName trims the hub suffix from it (internal/hubregistry/repository.go), so the sentence says the name is without the suffix."
---

## Changes

- F1: `Desktop.Add` renames a standing launcher whose path differs from its new one only in case, before it writes (`renameRecased` in `internal/desktoplauncher/desktoplauncher.go`).
- F2: `Desktop.Add` writes one launcher per shortname, named by the first hub listed, and its doc comment says so.
- F3: removed the sentence about tests not run from `_lym/landing/summary.md`; `lym loom validate-description` passes.
- F4 (fixed differently): the `machinecli` package doc says what name a launcher shows.
- F5: renamed the subtest to `LauncherNamesTheHubsBoardDirectoryShortnameAndFullName`.
- F6 (fixed differently): the `hubregistry` package doc says the package answers a name for every hub.

No test was added and no assertion changed, so there was no red-check.

Not verified: that the F1 rename changes a file name's case on a Windows desktop, native or reached from WSL.
A Linux rename between two names of one file can succeed and do nothing,
so if the WSL mount treats the two spellings as one file, the old spelling would stay, as it did before the fix.
No test drives the F1 or F2 cases.

The `lym gate test --guards` calls over the changed packages passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the directory fallback wording in the `hubregistry` and `machinecli` package docs leaves out the stripped suffix: fixed.
- fix-proposal, LOW, the same wording: fixed (merged with the line above).

## Disputed

## Deferred

## Handed to the parent

## Rulings
