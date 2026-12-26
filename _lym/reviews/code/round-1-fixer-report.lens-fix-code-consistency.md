```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F1 fix (`landing-fragment-earlier-facts.md`, last line) for agreement with its surroundings.

Sets left unchecked: none. F1's set is the fragment and the two templates that include it. The parent's repo-wide search found the old sentence only in the fragment, outside the paths it excluded (`.git`, `.lym`, `_lym`, `.scratch`).

no findings

The new line agrees with line 8 of the fragment ("how often it occurred") and with line 50 of `landing-template-describe-review.md`. Check 2's "a figure with no source" still holds.

Outside this fix's scope: `landing-template-describe.md:31` calls the run records a source "only" of manual-check items, while the fragment names them as a source of figures. The old sentence said the same, so the fix did not make it worse.

Tool calls:
- Read `contracts/stencils/landing/landing-template-describe.md`: my context held only grep lines of it.
- Read `contracts/stencils/landing/landing-template-describe-review.md`: my context held only grep lines of it.

No throwaway repository created.
