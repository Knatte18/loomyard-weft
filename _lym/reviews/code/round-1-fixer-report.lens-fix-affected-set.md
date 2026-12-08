```yaml
lens: fix-affected-set
outcome: reported
```

I re-ran the search for each of the four findings and found no member of any set left uncovered by the fix.

**Findings left unchecked:** none.

- **F1 (package cut and parts bound):** the hits for "eight packages", "parts_reason" and "past three" are the stencil (fixed), the spec's `parts_reason` key and its `parts-over-bound` entry, `orch-role.md:248`, and the parser's `partCount` and `PartsReason`.
  - The spec says `parts_reason` gives, for each part past the third, why it cannot merge. The stencil's new "its parts are cut by size" is that kind of reason, so the two still agree.
  - The "eight packages" lines in `docs/research/raddle/*` are historical research notes, outside the change set.
- **F2 (run count):** the sites are the spec (`line` key and `cost-runs` entry, both fixed), the stencil (both bullets fixed), the `costLines` comment and detail (fixed), and `doc.go:23` and `check.go:122`. Those last two say "misstates the run count", which is still true.
  - Every fixture states its count first, so none breaks under the first-match rule: `fixture_test.go:61`, `loomshed/raddlecheck_test.go:67`, `loomcli/raddleverbs_test.go:44`, `check_test.go:181` and `:277`, and the spec's example "1 run of one arras part; its cell reads too few runs".
- **F3 (approver text):** the split approval text appears only in `orch-role.md:241-250`. The spec and `docs/overview.md` name `raddle-approve` only as a verb, with no approval criteria to update.
- **F4 (bound detail):** the only "past the %d" was in `partCount`, now fixed. The prose texts say "past the third".

No findings.

I created no throwaway repositories.

Tool calls:
1. Grepped "eight packages", "parts_reason", "past the third" and "past three" across the `.md` and `.go` files (F1 and F4), since my context held only the files the fixer read.
2. Grepped "cost-runs", "run count", "N> runs" and `CheckCostRuns` (F2), to find run-count sites beyond the files in context.
3. Listed the `.md` files naming `raddle-approve` or the approval line (F3), to find other approver-facing texts.
4. Grepped those files for the approval wording (F3), to see whether `overview.md` and the spec carry approval criteria.
