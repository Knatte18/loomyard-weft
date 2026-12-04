```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged each reviewer proposal the fixer carried out, F20 to F25. One finding.

**[MEDIUM] F21's new row covers only setting a profile or moving an entry, not creating one, so the Bound promises more than the rows hold**

- **Changed text:** the D3 table row "set an entry's profile, or move an entry into a project, whose run_settings set beam.autonomy or a triage key" (operator, operator, operator), and the Bound clause "the row on an entry's profile and project keeps the orch from reaching those keys through a profile or a project".
- **Concrete case:** at `full`, the rows "make and release a darn task from triaged notes" and "make and release a motif task from a note that needs a Discussion" (the F25 split) are `orch`. When the orch creates a task, it can create it inside a project, or give it a profile, whose run_settings set beam.autonomy or a triage key. That is neither "move" nor a later "set", so the new row doesn't cover it.
  - Without the new row, the write reaches those keys through the project or profile, which is what the Bound says cannot happen.
  - If the new row is read as covering it, one write gets two verdicts at `full`: `orch` from the make row and `operator` from the profile-and-project row. That is the same two-verdicts defect F20 removed.
- **Evidence:**
  - The orch can make tasks at `full` under the D3 darn and motif rows.
  - `internal/boardengine/beammodes.go:75-76`: a task that names no profile takes its recipe's default profile. So a profile reaches every new task's chain, and the review's Issue for F21 says Seed-Child writes the profile block into the run's local layer.
- **Possible fix:** widen the row to "make, or set the profile or project of, an entry …". Or state in the row or the Bound that a task made at `full` takes its recipe's default profile and its source note's project, and that the orch names neither.

**No finding on the other proposals:**

- **F20:** a round past its spent budget now falls under the clean-accept row when clean and the widened refusal row when not. The arbiter's budget row is unchanged and the D4 criterion still matches it.
- **F22:** no problem found.
- **F23:** the claim holds. `ownTaskSetting` returns `any` (`internal/dobbyengine/tasksetting.go:259`), so `CarryAutonomyFull`'s `value != renamedAutonomyUnattended` never matches a boolean.
- **F24, F25:** the `None.` line in Open risks breaks no spec rule found, and the Q13 and Q14 texts agree with the added entries.

No throwaway repositories were created.

Tool calls:
- One Bash call read `ownTaskSetting` in `internal/dobbyengine/tasksetting.go` and searched for default-profile wiring (`internal/boardengine/beammodes.go`). My context lacked the return type F23's claim rests on and whether a new task gets a profile without one being named.
