```yaml
lens: fix-consistency
outcome: reported
```

I checked, through the fix-consistency lens, that the F10 change agrees with the text around it and that no twin of the stale clause was left behind.

no findings

- Both places that name `area-restrict-hygiene` now use the same past-tense wording: the index entry (`docs/research/README.md:320`) and the preamble (`docs/research/platform/landlock-trials-2026-12.md:11-12`). No other `.md` or `.go` file outside `_lym`/`.lym` mentions the slug, `closeInheritedDescriptors` or "inherited above standard error".
- The new phrase "removed from lym, the confinement moving to the tenter module" matches the wording F1 already uses in the sibling entries at `docs/research/README.md:316` and `:324`.
- `status: open` and the index outcome's opening `open;` are unchanged.
- The study's body records what the trials measured and makes no claim about lym's current code, so it stays as the fix said to leave it.

No throwaway repositories created.

Tool calls:
- grep of the repo's `.md` and `.go` files for the slug and the descriptor-closing phrases: to find twins outside the two edited spans, which my context did not show.
- grep of the study body for trial 7, descriptor and restriction wording: to check whether the body still says the descriptor closing is in place, since my context held only the study's first 20 lines.
