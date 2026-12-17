```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 and F2 changes agree with their sibling texts (fix-code-consistency lens).

Sets left unchecked: none.
- **F1:** I searched for the key and for `vet-issue` across `contracts`, `plugins`, `docs`, `internal/stopclass` and `internal/configcli`. `role-intake.md` is the only orch role text that leaves the key to the operator, and its line 40 now agrees with line 28 and the `vet-issue` entry at `docs/overview.md:2739`. The review rejected changing `plugins/ly/skills/board/SKILL.md:286`.
- **F2:** the claim of a saving appears in the summary's Tests section and in the message of commit 2d12d7bd4. The summary's figures match the report data: 340 processes and 338 git processes in both, CPU 2.107 + 0.932 = 3.04 s against 2.33 s on `neve`, and a run that started after the reseed commit.

Findings:
- **LOW:** `_lym/landing/summary.md`, Tests, "so no saving is claimed". The message of commit 2d12d7bd4 still says "so the package costs less CPU for the same coverage", which the new figures do not support. F2's summary line names that commit message. It cannot be amended, so the only options are to note it in the fixer-report or to correct it in a later commit message.

Tool calls (1 of 6): one grep for `intake_trusted_logins` and `vet-issue`, because my context held only some of the files that mention them. I created no throwaway repositories.
