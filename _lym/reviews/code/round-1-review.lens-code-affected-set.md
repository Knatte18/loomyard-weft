```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change the diff makes, I looked for what reads it, checks it or describes it.

**Per change, the affected set:**

- **Study preamble `outcome`** (`docs/research/run-time-savings-study.md:8-15`):
  - `cmd/lym/researchpreamble_test.go` (lines 28-30, 175, 201-209) still passes. `status` stays `open` and the outcome opens with `open`, so it matches the index check. The declined-reason check applies only to `status: declined`. Covered.
  - `pattern/PATTERN-research-preamble.md` requires a change that declines a study to update both the preamble and the index entry, and to leave the rest of the report as it was. The diff touches only the preamble and the index line. The rank 3 body (lines 157-180), the ranked table row (line 72) and "Notes filed" (line 309) are left alone, which is what the rule asks for. Covered.
  - `docs/research/README.md` preamble definition (lines 396-425): `outcome` records what was done. The new text says rank 3 is declined and why. Covered.
- **README index entry outcome** (`docs/research/README.md:524`):
  - The same test reads it: it opens with `open`, which agrees with the preamble's `status: open`. Covered.
  - It agrees with the preamble. The index's 16 "introduced or missed" equals the preamble's 8 + 8, and the index rule allows an index outcome shorter than the preamble's (README line 420). Covered.
- **Other readers of the study:** a repo-wide grep of `.md`, `.go` and `.yaml` files finds no other reference to `run-time-savings-study` or `code-round2-verify-fix` outside the two files the diff changes. Covered.
- **Commit message** (`1bed3074`): it has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed: no departure, no loosened check, no bug fix. Covered.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to check.
- **Stencil wording:** the diff changes no stencil. Not applicable.

**Findings:** none.

**Throwaway repositories created:** none.

**Tool calls:**
1. A grep for references to the study or task slug across the repo, plus a grep of `cmd/lym/researchpreamble_test.go` for its status and outcome checks. My context held the pattern background but not the test's code or other possible readers.
