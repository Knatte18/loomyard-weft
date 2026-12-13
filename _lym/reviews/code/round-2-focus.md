---
round: 2
focus:
  - "internal/gitexec/gitexec.go (runAttempt and runSpawning) with the `# Start retry` section of internal/gitexec/doc.go: when git runs under `lym tenter freeze` and its start is refused with EAGAIN, does the behaviour match what the code and doc promise about retry and about the error the caller gets?"
  - "internal/gitexec/gitexec.go (runAttempt, the remote path's stall timer and packet trace): with the freeze verb holding before git starts, what does the stall bound measure, can a healthy fetch, push or ls-remote be classified as stalled, and do the comments and doc.go say what the code does?"
  - "internal/planglyph/delta.go, where quarry spawns its own git in a task worktree outside gitexec: does the change either route that git through the freeze, or record the gap as accepted in a way the decision record supports, and do the Bound line in internal/gitexec/doc.go and _lym/landing/summary.md agree with it?"
  - "The descriptions of the freeze behaviour in internal/gitexec/freeze.go (FreezeRefusedError doc), internal/gitexec/doc.go (`# Tented starts`), pattern/PATTERN-gitrepo-client-boundary.md (`## Repository programs`) and _lym/landing/summary.md (including `## Merge danger`): do the refusal causes, the unfrozen exceptions and their reason, the direct-run cases, the exit status of a signalled git, the freeze duration and the blast radius each agree with the code and with each other?"
---

The first two entries cover the gating findings' area.
The last two cover the open choice about quarry's git and the text corrections.
