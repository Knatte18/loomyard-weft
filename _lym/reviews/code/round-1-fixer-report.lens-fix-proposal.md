Task: challenge the proposals the fixer carried out as proposed (F1 to F4).

**LOW — `_lym/landing/summary.md`, line 17 ("single real-tmux tests failed the same way as `lymfarm-run` with no sandbox at all")**
- The F1 fix narrowed the report's claim to the two tests that ran plain (runs 3 and 9).
- The summary was only partly aligned with that narrowing. Its F3 edit fixed lines 18-20, but line 17 still generalises to "single real-tmux tests".
- `TestStrandWindowTarget_RealTmux` never ran plain, so the report and the summary now state the claim at different widths.
- Suggested change: write "two single real-tmux tests" or name them.

The other proposals hold:
- **F1:** the new text cites runs 3 and 9 for the plain-mode failures. Run 9 had `SHELL=/bin/bash` set, which matches the claim that only the `SHELL`-alone fix is insufficient. It cites runs 4, 10 and 11 for the passes, and each of those matches its table row.
- **F2:** "run 2 showed no such wait" matches the report's own statement that the same subtests failed at once under the runner. The new sentence contradicts nothing else in the section.
- **F3:** the new summary text matches run 4 (`SHELL=/bin/sh` only, 8 of 8) and run 10 (`SHELL` and `LANG=C.UTF-8`, 10 of 10).
- **F4:** the README entry's description matches the report's content, and the link path is correct.

Tool calls: none; my context held everything the lens needed.
Throwaway repositories created: none.
