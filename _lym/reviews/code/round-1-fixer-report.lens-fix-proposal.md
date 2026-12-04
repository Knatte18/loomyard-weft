```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out as proposed (F1–F5).

- **MEDIUM**
  - **Changed text:** `contracts/stencils/loom/loom-rubric-code-review.md`, "A fix that needs a whole run of the tmux tier", the appended F2 sentence "…who has it made outside the run or rules which package's or test's run counts as the proof."
  - **Summary:** at Code-Review, where this finding is raised, the parent has no recorded way to rule which narrower run counts.
  - **Evidence:**
    - The task's scope is closed from the first Code-Review round, and `lym loom decision add` and `replace` refuse every caller (`orch-role.md`, Escalations from a child).
    - The "Cause `decision`" bullet leaves only `lym loom circling continue --in-scope`, or "file every other call as a board note before you accept".
    - The changed orch-role line forbids ruling in scope a finding that asks for the whole run.
    - The review format lets a held `decision` finding go `resolved` only with an `answer` quoting a listed added entry, and no new entry can be made.
    - A parent's ruling message to a fixer may still carry the call, but the reviewer cannot mark the finding resolved from it. The route that does work is to have the run made outside, or accept and file a board note, and the sentence does not say that.
    - The sentence also gives no severity or "defer to the parent" fix text. The neighbouring unrecorded-correction bullet gives both for the same kind of finding.

- **MEDIUM**
  - **Changed text:** `contracts/stencils/loom/loom-template-arbiter.md`, the new bullet "Record no call that asks … whole run of the tmux tier … name the package's or the one test's run that counts as the proof." (F4)
  - **Summary:** where the board entry itself asks for the whole run, the bullet tells the arbiter to replace that requirement with a narrower proof on its own authority.
  - **Evidence:**
    - A `--by arbiter` entry wins over the board entry (rubric: "an entry by the parent, the operator or the arbiter winning over the entry where they differ"), so the operator's acceptance bar is weakened without the parent or the operator seeing it.
    - The arbiter's mandate is only to "settle every call the board entry's design and the decision record's decisions already settle". A narrower proof contradicts what they settle.
    - The orch-role twin offers "Ask the operator for that run" as the first choice. The arbiter bullet drops it and gives no hand-on.
    - A concrete fix would be: when the board entry or the record itself asks for the whole run, hand on.

F1, F3 and F5: I built no breaking case. `role-autonomy.md`'s "take the narrower reading" supports F3's full-autonomy clause.

Tool calls (2):
1. `grep` over `orch-role.md`, `role-autonomy.md` and the rubric for held and `decision`-finding handling. My context showed only the escalation section's opening.
2. `sed` of `orch-role.md` lines 183–222 and the matching spans of `role-autonomy.md`. My context lacked the `Cause decision` and autonomy rules.

I created no throwaway repositories.
