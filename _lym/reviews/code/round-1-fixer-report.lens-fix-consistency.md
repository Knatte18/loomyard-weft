```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix set agrees with its sibling text and cross-references (fix-consistency lens).

**1. LOW: `_lym/landing/summary.md`, the "What changes" bullets on what the scan records and the "Design decisions" list of unsettled cases**
- **Summary:** the fix rewrote line 18 and line 29 of this file but left the nearby lists describing only the old scan.
- **Evidence:**
  - Lines 14–16 still say the scan reads categories only from `Category`, `TestCategory` and `Trait("Category", …)`. They also say it notes only "whether a file declares a category attribute type".
  - The code now also does these things:
    - reads NUnit `Property("Category", …)` (`source.go` addTraits);
    - records names an attribute argument gives a test or fixture (`TestName`/`DisplayName`, `TestMethod("x")`);
    - treats a file holding `#if` as having unknown categories (`parseSource`);
    - counts a type whose base list names `ITraitAttribute`/`PropertyAttribute` as a trait attribute type;
    - joins the parts of a partial class (`filter.go` partialClass).
  - Line 28's list of "anything the source does not settle" lacks renamed tests and `#if` files. Both of those now keep a class.
  - `internal/dotnetimpact/doc.go` was updated for all of these, so the summary now disagrees with its twin.

**2. LOW: `_lym/landing/summary.md` "Tests" section, lines 45–46**
- **Summary:** the test descriptions were not updated for the new rows and the new integration-step calls.
- **Evidence:**
  - Line 45 doesn't list the new `TestProject_TermsUnderFilter` rows:
    - fixture with arguments (`Fx`)
    - renamed test (`Named`)
    - partial class (`Split`)
    - `Property("Category", …)`
    - `ITraitAttribute` type
    - `#if` branches (`Cond`)
    - base outside the scan (`Own`)
  - Line 46 describes only the `TestCategory=Slow` skip. The step now also:
    - runs a call with its own `--filter` that replaces the tier filter (`scopes_integration_test.go`, the "call's own filter" block);
    - gives the shared-type sub-step a tier1 filter that rules out both projects, which pins the order of the two steps.

Everything else I checked agrees with the change:
- `internal/gatecli/doc.go`, `internal/gateslot/template.yaml` and `docs/dotnet-hub.md` match the F8 "runs unchanged unless none" behaviour.
- The `shareUnderTierFilter` doc comment matches its code.
- The `dotnetimpact` package doc matches `classTests`, `partialClass` and `newTestCase`.
- A search for leftover "keeps only the" or "trims the" wording in the gate docs found nothing stale.

Tool calls:
- One Bash call: grepped `internal` and `docs` for leftover per-class trimming or bound wording, and printed `summary.md` lines 12–20 and 43–48. My context showed the summary only before the fixer's edits, and the grep covered files outside the change set.

No throwaway repositories were created.
