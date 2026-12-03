---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed read (drop the first field when ParseHandle accepts it) would drop a handle-less entry's slug that looks like a handle, such as a1; the read also drops the first field when it is empty, which the writer leaves for an entry with no handle."
---

## Changes

- F1 (`internal/boardengine/events.go`): `boardWriteDraft` counts the entries its loop over `loaded` removes, and a merge names the upserted entry only when `removed > 0`; the doc comment says so. Commit `boardengine: fix F1, F3`.
- F3 (`internal/boardengine/events.go`): `MergesInWriteText` reads the slug as everything after the handle, so a slug holding spaces survives.
  A fork found the proposed rule drops a handle-less entry's handle-shaped slug, so the first field is dropped when it is empty or a handle.
  Fixed in a follow-up commit.
- F2 (`internal/reportengine/digest.go`): an event naming no slug after the handle lookup joins the no-entry group, `group` takes the slug alone, and the exception sentences left the `DigestGroup` doc and the change description.
- A fork found an over-long doc line; it is broken at the clause.
- No test added or changed, so none is red-checked: `TestBoardWritesRecordEvents` and `TestComputeDigest` hold no row for these cases and pass.
  Gate `lym gate test` for both packages: passed.
- `lym loom validate-description`: ok.

## Self-check

- fix-code-correctness: reported, no findings.
- fix-consistency: LOW, doc line over 120 characters — fixed as proposed.
- fix-proposal: MEDIUM, handle-less entry with a handle-shaped slug dropped from the read-back — fixed with a read that tells an empty handle apart.
- fix-affected-set: reported, no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
