```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed (F1, F2, F3, F4, F6–F10), using only what my context holds.

Findings:

1. **MEDIUM** — step 2 verdict "green, with a fault" against step 2's own evidence (F3 proposal).
   - Changed text: "Step 2 — Start: green, with a fault" and "The verdict stays green because tented agents did start and run".
   - The fix keeps green while the same section says the claims were not re-read and tented starts often die before their first prompt.
   - The reviewer's own F1 shows the tented session of `glyph-rename-format` never took its prompt.
   - Only `glyph-farm-gate`, `glyph-shout-test` and the sixth task's later session are shown running tented, and the last of those idled.
   - The plan's rule stops the trial at the first red step. A start that fails this often is a case for red, or at least for an explicit statement of why it is not.
   - The F3 `fix` allowed "keep or change its green verdict with that fact stated". The fixer's stated reason is thin.

2. **MEDIUM** — step 8 "green" next to a red step 3 (F8 proposal).
   - Changed text: "## Step 8 — Hosts: green".
   - The reviewer's own analysis says step 8 only reads a file. That file covers every agent on the machine since 2026-12-13, not `lyt` alone.
   - The new text also says the farm-gate run was the one tented run seen working, and no local gate tier ran.
   - A green step 8 reads as evidence for the tented policy. Its host list holds only what the proxy saw, so it says nothing about the refusals of step 3.
   - The README now says "step 8 is listed", while the report heading says "green". That is an inconsistency.

3. **LOW** — unverified figures copied from the review into the report (F2, F3, F4 proposals).
   - Changed text: the 11:07:56, 11:09:12, 11:10:59, 11:11:05, 13:50:51, 14:14 and 14:17:24 times, the `verify-1.log` and `verify-2.log` names, mail 8342, mail 8348, mail 8462 and the 14:12:54 autonomy time.
   - The fixer never read these sources.
   - The mail 272, 276, 277, 282, 311, 315, 318, 320, 322, 328 and 330 times were checked against the journal and match.
   - The other figures rest on the review alone.
   - The README and the report now state them as fact. The text does not flag them as taken from the review.

4. **LOW** — a date claim without support (F1 proposal).
   - Changed text: "the proxy events file holds no tenter start between 11:10:59 and 14:17:24".
   - The review says "14:17:24" and also says tenting was false "until 14:17:11".
   - The report cites the proxy events file, but that file is the aggregate of the whole machine.
   - It is stated as a plain fact, with no source named for the 14:17:11 and 14:17:24 pair.

5. **LOW** — step 4 states "autonomy full at 14:12:54", but the landing summary says "idled on a hold's question" (F4 proposal).
   - Changed text: the summary line "because the agent idled and mail to it was never read".
   - The report says the cause is not established.
   - The summary states it as a settled fact, "was never read". The report's evidence is only the absence of `read` events for three mails, and an inject that expired.
   - A missing `read` event is not proof that a mail was never read.

Throwaway repositories created: none.

Tool calls made: none (0 of 6); my context held every file I checked.
