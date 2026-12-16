```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals for F1 (option a), F2 and F3 as the fixer carried them out, from the context I already hold.

**LOW: over-long line in the new Setup bullet.**
- Changed text: `docs/research/area-trial-lyt-steps-4-7.md`, the `## Setup` bullet "The trial's precondition…". Its second line reads "but no tented local tier was seen running a test, since the one call failed in setup on `services/api/services/api: directory not found`."
- That line is about 140 characters. The code span alone is about 55, so the span exception for a line that is long only because of its span does not apply.
- The prose skill's line rule is under 120 characters of text per line. The fix could break the line after "a test,", before "since".
- The README outcome line is also long, but the lines around it are equally long, so I count that as existing convention and not a finding.

**No finding on the proposals themselves.**
- **F1 (a):**
  - The table row, the heading and the first bullet now agree: step 6 is green for a relayed post, and a direct post was not run.
  - The index sentence still attaches its "since a restarted hub's orch…" clause to step 5, so the added wording changes no other step's meaning.
  - The summary bullet carries the same wording, and `area-trial-lyt.md` was not touched.
- **F2:** The new bullet matches the report's own evidence in the step 4 paragraph: the call was not refused and failed in setup on the `services/api/services/api` path. The step 4 paragraph and the last finding are unchanged, as the proposal asked.
- **F3:** The reworded summary bullet matches step 6's second bullet, which says the post was accepted and came back undelivered from `lyt:CREEL`. It also matches the first bullet, which says the post went to `lyt:AUTONOMY`.

No throwaway repository was created.

Further tool calls: none, since the context already held every changed file and the review.
