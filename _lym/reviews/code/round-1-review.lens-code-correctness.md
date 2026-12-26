```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff, read-only.

The diff changes no Go function or branch. The units I ran are the registry entry, the prompt composition that uses it, and the instructions the fragment gives an agent.

**Cases run**
- **`stencils.go` embed and `entries` row, normal case:** `landing-fragment-earlier-facts` resolves to `landing/landing-fragment-earlier-facts.md`, and `go vet ./contracts/stencils` passes. Correct.
- **Writer prompt:** `ReadSet` reads the fragment and `FillWith` renders it with the table's values. `description_path` and `slug` are both set and required non-empty by `DescribeTable`. Correct.
- **Reviewer prompt:** the seat's own `Values` hold only `ready_path`, but `seatValues` copies the table's values first, so both markers are filled. Correct.
- **Fragment missing from the stencils directory:** `readInclude` returns an error, so no prompt is started with a gap. The seed pass covers every registry name, the new one included. Correct.
- **Empty slug or description path:** `requireValues` refuses it before composition. Correct.
- **Earlier description, one present:** `MultiLLMProducer.Call` renames `summary.md` to `summary-<20060102T150405Z>.md` beside it, before `seats.Run`. Both sessions therefore find it, and the name matches the fragment. Correct.
- **Earlier description, none:** nothing is archived, and "when the run has one" covers it. Correct.
- **Earlier description, several (a retried Describe):** the stamps are UTC and fixed-width, so the latest name is the one just replaced. Correct.
- **Resume with a live writer:** nothing is archived again, and the earlier file stays. Correct.
- **Two archives in the same second:** the second gets a `-1` suffix that the fragment's pattern does not name. It needs two Describe starts within one second, so it is no finding.
- **Board command, notes present:** `list-full` prints `{"ok":true,"tasks":[…]}`. The filter on `security-threat-model-page` printed its one note. Correct.
- **Board command, none filed:** an absent `filed_by` reads as null and never equals the slug, so it prints nothing. Correct.
- **Slug equality:** `filed_by` takes the slug of the session's name, which is `NameSlug`, the raw worktree name. The prompt's slug is `seedSlug`, also the worktree name. Correct.
- **`list-full` fails or the board file is absent:** `.tasks` is null, so jq reports an error and does not print an empty result. The failure is visible. Correct.
- **`markers_test.go` row:** the wanted markers match the two in the fragment. Correct.
- **Rule on figures, run on "flaky test X failed 7 times, cause Y" from the earlier description:** ambiguous, see the finding.

**Findings**
1. **LOW, `consistency`**, `contracts/stencils/landing/landing-fragment-earlier-facts.md:8-10`.
   - **Summary:** the fragment allows "how often it occurred" from the two sources, then says "Sizes, test results and other figures … never from these two". A flaky test's failure count fits both sentences, and it is one of the two cases the Goal wants served.
   - **Effect:** a strict writer may drop the count, or the reviewer may report it as "a figure with no source" (`landing-template-describe-review.md:48`).
   - **Evidence:** the Goal lists "findings, causes and counts" as allowed. Its sentence on figures has no "never from these two"; the diff added that.
   - **Fix:** say that the figures rule covers figures the current tree or the run records can give, and that a count only these two sources hold may be used.

**Tool calls (2)**
- `NameSlug` and `pairSlugOf` definitions, and `strandName` uses in `boardcli`: my context lacked where the session name's slug comes from.
- `stencilstore/pins.go`, the comments and signatures of `skew.go` and `reconcile.go`, and `go vet ./contracts/stencils`: my context lacked how a newly added stencil is seeded and pinned.

I created no throwaway repository.
