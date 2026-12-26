```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, meaning everything the diff's changes force outside the lines it touches.

**List: per change, the set found, covered or not**

1. **New stencil `landing-fragment-earlier-facts`** (embed, var, `entries` row)
   - Disk/registry match (`registry_test.go`, both directions): covered, since file and row both exist.
   - Marker pin (`markers_test.go:27`, `description_path` and `slug`): covered, and it matches the fragment.
   - `roleOpeningStencils`: not needed, since the fragment opens no role.
   - Hub copy seeding goes by registry `Names()`: covered. A hub's own edited template without the include still renders.
   - `jobPhraseRows` and `repeatedLineList`: no row forced. `PATTERN-one-job-text` asks for one only when copies are merged, and here there is one text and two includes.

2. **Include in both Describe templates**
   - `DescribeTable` sets `slug` and `description_path` as table values, and `seatValues` copies them to the reviewer: covered.
   - `ReadSet` and `FillWith` resolve the bare include for both seats, and `CheckMarkers` covers the fragment's markers: covered.
   - Other builders and fixtures (`shuttleparity/seats.go`, `shedrecipe` and `loomrecipe` fixtures, `envkit`): these go through `DescribeTable` or name only the stencil. Nothing to change.
   - The template header comments say "every marker below" is a top-level substitution. The header is dropped at render and other includes already stand under the same text. Nothing to change.

3. **New behaviour: Describe reads the archived description and the notes the run filed**
   - `landingshed/doc.go:225`: covered.
   - `docs/overview.md:2366-2380` describes Describe's inputs in part and claims no closed source list, so the diff leaves it true.
   - `loom-final-summary-spec.md`, "Figures": it governs agreement and improvement claims only. No conflict.
   - `beam-template-describe.md` and `darn-template-write.md`: separate jobs with no "only these sources" list. Not affected.
   - The archive name written by `archiveStaleOutput` and the `filed_by` stamp in `stampFiledBy`: both match the fragment.
   - Reviewer check 2: updated, but it disagrees with the fragment on counts. See finding 1.

4. **Rule documents**
   - No PATTERN change is declared and none is needed. `PATTERN-stencil-ownership` and `PATTERN-one-job-text` hold.
   - `PATTERN-research-preamble`: the retro `retro-20261223-153109` mentions that the earlier description is not on the list, but its proposal 2 is already recorded as done and never proposed this source. No update forced.
   - Research reports citing template line numbers are dated to a commit. Not affected.

5. **Commit message**
   - It matches the diff, carries no measured claim and needs no departure trailer. No declared PATTERN changes to land.

**Findings**

1. **LOW, class `consistency`**, `contracts/stencils/landing/landing-fragment-earlier-facts.md:8-10`
   - Summary: the fragment allows "how often it occurred" as a fact from the two sources, then says "other figures" come "never from these two". An occurrence count is a figure, so the two lines conflict for the reviewer.
   - Effect: check 2 of `landing-template-describe-review.md` (lines 48-50) reports "a figure with no source" while calling the earlier description a source for a fact the diff cannot show. A reviewer who follows the fragment's last line can therefore flag a flaky test's count, which is one of the facts the record's `## Goal` wants carried over.
   - Fix: make the last line exclude such counts, for example "Sizes, test results and other figures the current tree or the run records can give come from there, never from these two."
   - Evidence: fragment lines 8 and 10, `landing-template-describe-review.md:48-50`, and `decision-record.md` `## Goal` ("each flaky test's count and cause"; "such as findings, causes and counts").

**Tool calls**

- The preambles of the two research reports that cite the Describe templates, their index entries, and `PATTERN-research-preamble.md`: my context held only grep hits for the reports and not the pattern file.
- `docs/overview.md:2374-2392`, plus a search for other readers of the "Read only these sources" text, `description_path` and `jq` use: my context ended at line 2376 and had no such search.

I created no throwaway repository.
