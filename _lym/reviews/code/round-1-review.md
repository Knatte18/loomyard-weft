---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-correctness
    location: contracts/stencils/landing/landing-fragment-earlier-facts.md:10
    summary: "The fragment lets both sessions take \"how often it occurred\" from the two sources, then bans \"test results and other figures\" from them, so a flaky test's failure count is both allowed and forbidden."
    fix: "In contracts/stencils/landing/landing-fragment-earlier-facts.md, replace the last line, \"Sizes, test results and other figures come from the current tree and the run records, never from these two.\", with \"Apart from such a count of how often something occurred, every figure, a size or a test result included, comes from the current tree and the run records.\" Keep its two-space indent. Change nothing in the two templates: both include this fragment, and the reviewer's line under check 2 then agrees with it."
---

The diff builds what the board entry asks for, with one contradiction in the new rule's wording.

### [MEDIUM] The rule on figures takes back the counts the rule on facts allows

**Location:** `contracts/stencils/landing/landing-fragment-earlier-facts.md:8-10`

**Issue:** Line 8 names "how often it occurred" among the facts the earlier description and the notes may supply.
Line 10 says "Sizes, test results and other figures come from the current tree and the run records, never from these two."
A flaky test's failure count is a figure about test results, so it falls under both lines.

The Goal names "each flaky test's count and cause" as one of the two cases that stopped a session, and lists "findings, causes and counts" as what the sources are for.
Its own sentence on figures has no "never from these two"; the diff added that.

A writer that follows line 10 drops the count or stops to ask again.
The reviewer reads the same fragment, and check 2 of `landing-template-describe-review.md:48` has it report "a figure with no source".
The line added at `landing-template-describe-review.md:50` calls the two sources valid for a fact the diff cannot show, but does not say whether a count is one.

All three lenses reported this at LOW.
It is raised to MEDIUM because it touches one of the two cases the task exists for.

## Focus answers

- **Prompt composition:** no defect.
  `DescribeTable` sets `slug` and `description_path` as required table values, `seatValues` copies them to the reviewer, and `ReadSet` resolves the include for both seats.
  The fragment has its registry entry and its marker row, and seeding follows the registry's names.
- **Board command:** no defect.
  Run read-only, `lym board list-full` prints `{"ok":true,"tasks":[…]}`.
  The one entry stamped in this board holds its run's slug in `filed_by`, and the filter prints nothing for this task's slug.
  The stamp takes the slug of the session's name, which is the worktree name, as is the slug in the prompts.
- **Archived description:** no defect.
  `archiveStaleOutput` renames `summary.md` to `summary-<UTC stamp>.md` beside it before either session starts.
  With no earlier file nothing is archived, which "when the run has one" covers, and with several the latest stamp is the one just replaced.
- **The templates read whole:** F1 is the only disagreement.
  The included item fits the writer's "Read only these sources" list and stands before the description in the reviewer's reading order.
  "Check each such fact against the current diff" and the reviewer's "unless the diff contradicts it" agree: the diff can contradict such a fact, not prove it.

## Rejected

- The fragment's `summary-<UTC time>.md` does not name the `-1` suffix of a second archive in the same second: this needs two Describe starts within one second.
- The reviewer's include and its added line under check 2 are not named by the board entry: they are forced, since the reviewer would otherwise report facts from sources it does not know.
- `docs/overview.md` does not mention the two new sources: its passage on `Describe` gives no closed list of sources, so it stays true.
