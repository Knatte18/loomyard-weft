```yaml
lens: fix-code-consistency
outcome: reported
```

No findings.

- **F4 set (headroom trigger wording):** The grep finds only two statements of the trigger. These are `contracts/specs/loom-discussion-spec.md:49` and `contracts/stencils/pattern/pattern-directive-designer.md:21`. The fix changed both and they now agree. The other hits are lint, check and doc wording about growth "past the headroom line". They are not trigger statements, and they already cover the above-the-line case.
- **F1–F3 set (overview lines against their backgrounds):** I did not re-run these sets. The fix restores text the review quoted from the backgrounds, and I did not re-read the backgrounds.
- **`PATTERN.md` size:** The 13,470-byte figure and the 2,094 margin in `_lym/landing/summary.md` match the `wc -c` output in context (15,564 − 13,470 = 2,094).

Calls made:
1. `grep` across `.md`, `.go` and `.yaml` files for the headroom-trigger phrase. I ran it to find other statements of the trigger beyond the two files the review named. My context had only those two files.

No throwaway repositories created.
