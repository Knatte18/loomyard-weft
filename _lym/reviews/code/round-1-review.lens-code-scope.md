```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing the diff's changes to the board entry's goal points and back.

**Decisions** (`decision-record.md`, `## Goal`; it has no `Added after Discussion` entries)
- G1: list the latest archived description as a source, when the run has one, and the board notes the run filed.
- G2: they are a source for facts the diff cannot show, such as findings, causes and counts. Each fact is checked against the current diff, and the text is not copied.
- G3: sizes, test results and other figures come from the current tree and the run records.

**Per change**

| Change | Traces to |
|---|---|
| New `landing-fragment-earlier-facts.md`: the two sources and their rules | G1, G2, G3 |
| Include in `landing-template-describe.md`, under "Read only these sources" | G1 |
| Include in `landing-template-describe-review.md` | Forced by G1 and G2: the reviewer reports a claim or figure with no source, so it would reject facts taken from sources it does not know |
| New line under check 2 of the review template | Forced, same reason |
| `stencils.go` embed variable and registry entry | Forced: the registry test requires an entry for each stencil file |
| `markers_test.go` row | Forced: a row in an existing table, with no new test function |
| `landingshed/doc.go` line | Forced: the package doc describes what both sessions read |

No change traces to none.

**Per decision**
- G1: built by the fragment's first two sentences and the writer include, forced through to the reviewer.
- G2: built by the fragment's third and fourth sentences. "What was found, its cause and how often it occurred" covers findings, causes and counts.
- G3: built by the fragment's last sentence.

**Findings**

1. LOW, `consistency`, `contracts/stencils/landing/landing-fragment-earlier-facts.md:10`: the closing "never from these two" can be read as taking back the counts G2 grants.
   - Line 8 allows "how often it occurred". Line 10 then says "Sizes, test results and other figures … never from these two".
   - A flaky test's failure count, one of the two cases that prompted the task, is both a count and a figure about test results.
   - The goal has no "never from these two"; the diff adds that wording.
   - Fix: exempt the count on line 10, for example "Every other figure, such as a size or a test result, comes from the current tree and the run records."
   - Evidence: fragment lines 8 and 10; the goal's second and third idea bullets, and its sentence naming "each flaky test's count and cause".

No finding of class `scope`: no unrequested change and no unbuilt decision.

Tool calls: none. Throwaway repositories created: none.
