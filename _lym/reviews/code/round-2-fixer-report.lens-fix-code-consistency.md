```yaml
lens: fix-code-consistency
outcome: reported
```

No findings.

The F2 edit at `_lym/landing/summary.md:41-44` agrees with the rest of the description, and no twin text was left unchanged.

- **Possible conflict:** line 32 says "A strand found dead after a `none` marker is still revived once." Line 43 says a strand that appears after a `none` marker is revived only at the next status write or due re-step. The two cases differ. Line 32 covers a strand found dead after the marker, and line 43 covers one that appears after it. Both read as correct. I raise it only as a possible wording tension and don't count it as a finding, because line 32 is outside the changed hunk and the review didn't flag it.
- **Other mentions:** lines 16, 20-21 and 30-31 mention the revive and the marker. None claims that every live strand keeps its probe passes.
- **F1 (set unchecked):** it is a decision finding with no change to make, so there was no set to recheck.

Tool calls and throwaway repositories:
- 1 call: grep of `summary.md` for `none`, strand, probe-pass and revive claims. My context held only lines 30-54 of that file.
- Throwaway repositories created: none.
