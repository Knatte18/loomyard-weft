```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix change set agrees with its surroundings.

1. **MEDIUM** — `darn-fragment-make-change-gated.md`, item 1's new `tier3` rule against item 3's unchanged fallback.
   - Item 1 now says "running `tier3` is the operator's call" and has the writer ask first.
   - Item 3 still says a test the measuring call does not reach, "one of a tier the key does not run", "runs through `lym gate test --tier <its tier> …`", with no `tier3` exception. No gate key runs `tier3`, so a `tier3` test class needed for a value or a tool's behaviour falls straight into that sentence and the writer runs it unasked.
   - "learn it from a test you write in the repository, in the tier the hub runs that tool's tests in" leads to the same place when that tier is `tier3`.
   - `pattern/PATTERN-test-speed.md:65-69` ("No gate runs `tier3`… Running it is the operator's call") covers every such run, not only a reported failure's.
   - The new header and doc-comment sentences name only "a reported failure's `tier3` test", so they match item 1 but not that rule.

2. **LOW** — `_lym/landing/summary.md`, the sentence "Step 3's "run no gate yourself" rule now counts that run as an exception".
   - The rule is item 3 of Step 4's list. In the same paragraph, "Step 3 settles it" means the template's `## Step 3 — Check the entry before any code`.
   - This is the clash F4 fixed in the fragment, left in its twin in the description.

Everything else I checked agrees: the fragment header, the `stencils.go` and `spec.go` comments, both test constants, and the template's Step 3 handling of a parent's answer.

Tool calls:
- Grep of `darn-template-write.md` and the darn docs: my context did not hold the template's steps.
- Read of template spans and a `tier3` grep across stencils: needed the Step 3 text, and to find any sibling `tier3` rule (none outside the changed fragment surfaced).
