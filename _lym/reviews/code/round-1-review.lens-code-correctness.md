```yaml
lens: code-correctness
outcome: reported
```

code-correctness: I traced `followupNoteSlug` and the new `followup_slug` fill in `reportPassage` with concrete inputs.

**Function and branch list**

| Function / branch | Case run | Correct? |
|---|---|---|
| `followupNoteSlug`, no cut | `"fix-the-thing"` (13 bytes). Room is 22, so there is no cut. Result: `fix-the-thing-decisions` (23). | yes |
| `followupNoteSlug`, boundary at the room | A 22-byte slug is left uncut, giving 32 bytes. A 23-byte slug is cut to 22, giving 32 bytes. | yes |
| `followupNoteSlug`, cut ends in a hyphen | `measure-gate-time-per-package-ab` (32) is cut to `measure-gate-time-per-`, the hyphen is trimmed, and the result is `measure-gate-time-per-decisions` (31). | yes |
| `followupNoteSlug`, empty slug | `""` gives `-decisions`. The board requires a slug, so this input cannot reach the function. | n/a |
| `followupNoteSlug`, two task slugs with the same first 22 bytes | `measure-gate-time-per-package-ab` and `measure-gate-time-per-package-cd` both give `measure-gate-time-per-decisions`. | **no** (F1) |
| `followupNoteSlug`, 31–32-byte task slug ending in `-decisions` | `measure-gate-time-per-decisions` (31) is cut to `measure-gate-time-per-`, trimmed to `measure-gate-time-per`, and gives `measure-gate-time-per-decisions`: the task's own slug. | **no** (F2) |
| `followupNoteSlug`, non-ASCII slug | The board puts no character-set rule on slugs (`internal/boardengine/task.go:531`). A multibyte rune that straddles byte 22 is split, so the result is invalid UTF-8. | **no** (F3) |
| `reportPassage`, `followup_slug` fill | The result is never empty, so the stencil fill cannot fail on this marker. An empty `reportDir` still returns before any fill. Fill errors still come back wrapped. | yes |

**Findings**

F1: MEDIUM, design. `internal/darnengine/spec.go:272-277` (`followupNoteSlug`).
- **Summary:** two research task slugs longer than 22 bytes that share their first 22 bytes, once trimmed, get the same note slug.
- **Effect:** the passage tells each writer that "a later spawn rewrites the same note". The board refuses `add` on an existing slug with "pick another slug, or edit the existing entry" (`internal/boardengine/expect.go:71`). So task B's writer edits task A's follow-up note and erases the decision findings A's note listed. Sibling research slugs that differ only in a trailing qualifier are a realistic case.
- **Precedent:** the repository's own fix-slug cut adds a hash tail for exactly this case (`internal/adoptcli/fixloop.go:94-104`). This cut has none; the change description records the clash as an accepted open risk.

F2: LOW, design. `internal/darnengine/spec.go:272-277`.
- **Summary:** a task slug of 31 or 32 bytes of the form `&lt;P&gt;-decisions`, where `P` is 21 or 22 bytes, gets a note slug equal to its own slug.
- **Effect:** the writer is told to file the note under the running task's own slug. The board refuses `add`, and its way forward is to edit the existing entry, which here is the task's own entry.

F3: LOW, design. `internal/darnengine/spec.go:274` (`slug[:room]`).
- **Summary:** the cut counts bytes, not runes. The board accepts non-ASCII slugs (only a length check and a file-name check, `internal/boardengine/task.go:511-536`), so a rune split at byte 22 leaves invalid UTF-8 in the prescribed slug.
- **Effect:** the note slug is invalid UTF-8, and a JSON round trip would turn the split bytes into a replacement character.
- **Precedent:** `internal/beamcli/mergeparent.go:137` cuts the same way.

I created no throwaway repositories.

Tool calls:
1. grep of `internal/boardengine` and `internal/boardcli` for duplicate-slug and character-set handling. My context did not show what the board does when `add` names an existing slug, or whether it puts any character rule on slugs.
