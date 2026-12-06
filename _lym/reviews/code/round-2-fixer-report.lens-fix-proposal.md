```yaml
lens: fix-proposal
outcome: reported
```

Task restated: challenge the reviewer's F1 and F2 proposals as the fixer carried them out.

**Findings**

1. LOW. `internal/farmlisten/uvlock_test.go`, `TestArchiveRefusesAWheelWhoseSHA256IsNotTheLocks`. Recorded hashes cannot match served bytes, so the test now has no wheel that should pass.
   - A defect in `Archive` or `copyVerified` (`uvlock.go:525`) that rejects every wheel, such as comparing the digest to the wrong field, still passes. It still returns the error naming `mcp-1.17.0-py3-none-any.whl has the SHA-256`, and it leaves no `mcp-` file.
   - The old test had a matching `good` wheel, though it never asserted that wheel's outcome either. The new test does not assert accepting a matching wheel.
   - The fixer's red-check (`got == ""` condition) does fail the test, so a skipped check is caught. An always-reject check is not.
   - The reviewer's proposal asked to keep served bytes unchanged, which is what causes this. Accepting the gap is defensible, since the recording rule forbids hand-set hashes.

**Checked and holding**

- **F1:** `hub.hold` (`internal/farmlisten/accept.go:232-237`) sets `h.held` under `h.mu` before `writeRecord` writes `Farms`. A state with `len(Farms) == 1` therefore implies the hold, and each subtest dials one farm, so the predicate is exact.
- **F2 extras row:** the `tomli` marker `<= '3.11'` holds only on CPython 3.11.0. The row's comment says so, and the fixer's break of the edge-extra enqueue failed the row, so the choice is deliberate rather than fragile.
- **F2 recording:** the fixer's check showed every non-blank line of `pydantic.uv.lock` appears verbatim in the original lock.

**Calls**
1. Read `internal/farmlisten/accept.go`, `hold`: the order of the `h.held` write and the record write was not in my context, and F1's proposal rests on it.

No throwaway repositories created.
