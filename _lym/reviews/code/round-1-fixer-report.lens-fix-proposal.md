```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (lens fix-proposal).

Proposals checked: F1, F4, F5, F6, F7, F10, F11, F12. Proposals changed or hand-built (F2, F8, F9) are out of this lens.

**MEDIUM — F12: `contracts/orchrole/orch-role.md:484` now lets the orch run the verbs that put issue bodies in its context.**
- **Changed text:** "never run `lym board intake start` on your own, at a wake, a landing or any other time."
- **Summary:** The line used to forbid every `lym board intake` verb for the orch. It now forbids only `start`.
- **Evidence:**
  - The same bullet, lines 482–483 as read, says "An issue of this hub's own repository reaches the board through intake, so no issue body enters your context." The narrowed rule no longer enforces that sentence.
  - The guard bounds only the intake agent's strand, through `IsStrand` and `BoardListing`. When the orch runs `lym board intake list --full` or `import`, the board applies no bound.
  - The review's proposed text drops the case it was meant to carry over from "never run `lym board intake`".
- **Concrete case:** an orch at a wake runs `lym board intake list --full`. Nothing in the contract forbids it, and the issue bodies, including outsider text, enter the orch's context.
- **Fix:** forbid every `lym board intake` verb the orch runs on its own: "never run `lym board intake` on your own, at a wake, a landing or any other time", keeping `start` named as the verb the orch runs when the operator asks. The `ly:board` skill line the fixer added also says only that agent runs `list --full`, `import` and `close`, which fits the wider ban.

No other finding for F1, F4, F5, F6, F7, F10 or F11.

- **F1:** `retrocli.openBoard` only runs from the prime, so `hubgeom.IntakeRecordPath` resolves, and an intake strand's `lym retro` now fails at `judgeIntakeAdd` because the task is `KindTask`.
- **F7:** `ImportAsNewNote` passes, so import sets no placement field.

I made no further tool calls and created no throwaway repositories.
