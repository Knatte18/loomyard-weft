---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1 (fixed as proposed), commit `f19fbe9ab` `pattern: fix F1 — admit the session directory under § Temp root`.
  `pattern/PATTERN-lym-files.md` § Temp root:
  - The Rule line now admits `internal/lymtemp`'s session dir for a process that outlives its starter.
  - The section's opening paragraph names the session directory beside the run directory.
  - A new bullet after the run-directory bullet describes the session directory:
    its `s` plus four SHA-256 bytes name, made by `lymtemp.SessionDir` 0700 and refused unless private,
    its use as a confined agent session's `TMPDIR`, and that it stays until the root is cleared.
  - The inherited-root bullet covers a run or session directory,
    and its last sentence reads that no code hands a child a `TMPDIR` that is not a run directory or a session directory.
  - The `Root.Sweep` bullet states that the sweep takes only `r`-prefixed entries, so it never takes a session directory.
  - The unverified fact: no test or index repeats the Rule line; it occurs only in `pattern/PATTERN-lym-files.md` outside archived research prompts.
    The `internal/pattern` package's tests passed through the gate after the edit (71 passed, 0 failed).
- No test added or changed, so no red-check applies.
- F2 is a `decision`-class finding held by the parent and is left out here.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
