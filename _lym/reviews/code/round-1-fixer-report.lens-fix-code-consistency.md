```yaml
lens: fix-code-consistency
outcome: reported
```

No other doc cites the report's verdicts, so the README entry and the summary are the only siblings.

Findings (each is the changed text, a severity, a summary and the evidence):

1. **LOW** — `_lym/landing/summary.md`, the step 3 bullet. It calls the gate-refused run "the test-only run" and then calls the farm run "a test-only change". The report says the refused run (`glyph-shout-test`) made no commit, so "test-only run" is wrong for it. "The third tented run" also counts `glyph-rename-format`, whose tented session died, so the ordinal reads as if it were a working tented run. Evidence: report step 3 ("Its branch holds no commit of its own beyond `main`") against the summary's wording.
2. **LOW** — `docs/research/area-trial-lyt.md`, step 3 intro. It says "the sixth task was already filed", and the report does not support that. `glyph-closed-probe` is called the sixth task, and its darn start was torn down at 14:46:53. The gate refusal came at 14:21:40, so the filing time is not in the report. F2 asked for a reason why step 4 started, and the fixer supplied one that the report doesn't back. Evidence: step 3 against the Step 4 times.
3. **LOW** — step 4 timeline. It says the darn start died twice, at 14:46:53 and 15:09:18. It then says "The agent that then ran" asked its parent at 15:09:54 (mail 318), 36 seconds after the second teardown, with a comment edit already committed as `00cae2a`. The report does not say how an agent ran after the last teardown. The sequence is internally unexplained. Evidence: mails 311, 315 and 318 as quoted in the journal and the report.

The set searches found no other file that cites the report's verdicts. Mails 272, 276, 277, 282, 311, 315, 318, 320, 322, 328 and 330 match the journal lines already in context.

Findings whose set I left unchecked: F3 (the tented-start failure times and the `loom-halt` friction notes) and F9 (the 8342/8348/8462 mails). Both sources are outside this worktree and my tool cap went on the repo-wide search.

Calls made:
1. `grep -rn` over the worktree for `area-trial-lyt`, `steps 1 to 3` and `glyph-closed-probe`: I made it because my context lacked any search for other docs that cite the report's step verdicts.

I created no throwaway repositories.
