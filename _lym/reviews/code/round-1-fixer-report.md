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
---

## Changes

- F1 (`internal/configengine/set.go`, `config.go`, `doc.go`):
  `Unset` writes `SparseBaseHeader` for a sparse base layer, and the new `emptyLayerComment` for any other layer, when the removal leaves no bytes.
  `TestSet` gained two unset rows: a machine file's only key (comment-only file, key gone) and a hub base file's only key (exactly `SparseBaseHeader`).
  `TestRereadListenerConfig` gained `ACommentOnlyMachineFileIsRead`, which reads `Enabled` false from the hub file beside a comment-only machine file.
  The strict load accepts a comment-only machine file: that row loads one.
- F2 (`internal/gatecli/farm.go`): the empty-file loop moved into `emptyGateConfigFile`; `rereadListenerConfig` runs it before and after `gateslot.LoadConfig`, and its doc comment says the window is only narrowed for in-place writers.
- F3 (`internal/gatecli/farm_test.go`): `TestRereadListenerConfig` rows gained a `machineFile` field and the row `AnEmptyMachineFileKeepsTheLast`.
  `ConfigFiles` needed no `FindBaseDir` under `Anchor`.
- F4 (`internal/configengine/set_test.go`): a `TestSet` row with `jsonEntries` over an existing file.
- F5 (`internal/configengine/edit_test.go`): a `restores` field; the refused machine save, the refused local save and the empty write over a pre-existing file assert `!os.SameFile`.
- F6 (`internal/gatecli/farm.go`): `runFarmListen` refuses on an empty gate file before the enabled check.
  After the self-check, the message also tells the operator to write a key or a comment line into a file that stays empty.

Red-checks, each by breaking the code in the working tree and running `lym gate test` on both packages with a `-run` filter; every test failed, and the code was restored (git diff showed only the intended changes):
- `TestSet` unset rows: `Unset` made to skip the comment write; both rows failed with the file `""`.
- `TestSet` JSON-entries row: `setEntries` back to `os.WriteFile`; failed with "rewrote ... in place".
- `TestEdit` restore rows (all three): the two restore writes back to `os.WriteFile`; each failed with "restored ... in place".
- `TestRereadListenerConfig/AnEmptyMachineFileKeepsTheLast`: the loop limited to the hub file; failed with `Enabled:false` against the kept `Enabled:true`.
- `ACommentOnlyMachineFileIsRead` was not broken separately: it passes only if a comment-only file loads and is not kept as `last`.

## Self-check

- fix-code-correctness, LOW: a permanently empty file left by an older `Unset` makes the start-up refusal's "re-run" misleading. Fixed: the message adds the way forward for a file that stays empty.
- fix-proposal, MEDIUM: the same case as above. Merged with it; fixed the same way.
- fix-consistency, LOW: the package doc did not name the comment-line rule of `Unset`. Fixed in `doc.go`.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
