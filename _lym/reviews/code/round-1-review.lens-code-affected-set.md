```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's three research-doc edits force outside the lines they touch.

**Per change, the set found:**

1. **New report `docs/research/trial-step3-rer-c9a015-decisions.md`**
   - Index entry in `docs/research/README.md:421-423`: covered. The status opens the outcome line, and the outcome is a shorter, consistent form of the preamble.
   - Preamble fields (`date`, `commit`, `by`, `status`, `outcome`) under `pattern/PATTERN-research-preamble.md`: covered for shape, and `status: open` is right for a new study. Whether the field values are true belongs to other lenses.
   - Back-references from the parent report `area-trial-sandboxes-round-3.md`: its index entry is updated (`README.md:413`), but its preamble is not. See finding 1.
2. **Outcome edit to `docs/research/trial-step3-rer-1b9c97-decisions.md:10-11`**
   - Its index entry in `README.md:418-420`: covered. Both carry the same added clause, and status stays `open` in both.
   - The rest of that report stays as it was, as the pattern asks: covered.
   - Its reference elsewhere, `trial-step3-rerun-cs-sbone.md:10` and `README.md:416`: these name only the second rerun and need no change.
3. **Index edit for `area-trial-sandboxes-round-3` (`README.md:412-413`)**
   - That report's own preamble `outcome`: not covered. See finding 1.
4. **Commit messages, stencils and PATTERN changes**
   - The range's one commit carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and needs none.
   - The diff touches no stencil.
   - The directive declares no PATTERN change, and the diff touches no `PATTERN.md` or `pattern/` file.

**Findings:**

1. **BLOCKING · consistency · `docs/research/area-trial-sandboxes-round-3.md:8-17`.**
   - The diff adds "a third rerun is green on `cs` (`trial-step3-rer-c9a015-decisions`)" to this study's index entry (`docs/research/README.md:412-413`). It leaves the report's own preamble `outcome` unchanged: that outcome still ends at the second rerun (line 16) and "nothing has yet acted on the other findings" (line 17).
   - This breaks `PATTERN-research-preamble`, which says a change that acts on a study "updates the report's preamble and its index entry in the same change" (`pattern/PATTERN-research-preamble.md:18`, also `docs/research/README.md:38`). The index entry and the preamble now disagree.
   - Fix: add the same third-rerun clause to the preamble `outcome`, as was done for `trial-step3-rer-1b9c97-decisions.md`.

**Tool calls:**
1. Grep of `docs/` for references to the two trial reports and `tent-local-tcp-blocks-vstest`, plus the area report's rerun lines and `README.md:395-412`. My context lacked the other files that reference the changed reports.
2. The preambles of `area-trial-sandboxes-round-3.md` and `trial-step3-rerun-cs-sbone.md`. My context lacked them, and I needed them to compare against their index entries.

No throwaway repositories were created.
