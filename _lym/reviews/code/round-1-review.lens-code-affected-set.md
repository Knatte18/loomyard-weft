```yaml
lens: code-affected-set
outcome: reported
```

Restating my task: code-affected-set lens. For each thing the diff changes, find what reads or asserts it and report any member the diff leaves wrong.

**List per change:**
- **No change exists.** HEAD is `a13411626278fa2fd3fee84ea85abc602e822ff4`, the same commit as the review base. `git diff` and `git log` over the range are empty, so no signature, output, key, message, file shape or behaviour changed, and no affected set follows.
- **Repository's own rules.** With no diff, no PATTERN entry is touched. One rule is still worth checking: `PATTERN-research-preamble` says a change that "acts on, declines or replaces a study" updates that study's preamble and index entry.
  - The board body names the study `docs/research/farm-dotnet-live-trial.md`, and the close decision declines the warm tree.
  - The study does not settle the warm tree. Line 47 says it "is not decided by this trial", and line 109 calls the question "still open".
  - Its preamble outcome (lines 9–15) still reads true at HEAD: "a shared build on the farm and the timed farm runs are still open". The farm restore failure keeps both open.
  - The `docs/research/README.md:240` index entry is also still accurate.
  - So the empty diff leaves nothing in that study wrong. Covered, no finding.
- **Stencil wording:** no stencil changed. Not applicable.
- **Declared PATTERN changes landed:** my directive declares none. Nothing to check.
- **Commit messages and departures:** the range has no commits, so there are no trailers to judge. Not applicable.

**Findings:** none.

**Throwaway repositories created:** none.

**Tool calls:**
1. I read the head and preamble of `docs/research/farm-dotnet-live-trial.md`, its warm-tree mentions and its `docs/research/README.md` index line. The manifest did not include that study, which the board body names and `PATTERN-research-preamble` governs.
