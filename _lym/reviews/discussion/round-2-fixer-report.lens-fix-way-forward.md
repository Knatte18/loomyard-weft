```yaml
lens: fix-way-forward
outcome: reported
```

Task: check through the fix-way-forward lens that each step the F1 fix added can be carried out and makes progress.

**Ways forward the fix introduced:**
1. D4: the dobby step calls D2's `internal/friction` copy function once for each slug the scan found, from the slug's run subdirectory into the attempt directory, using a temp name and then a rename.
2. D2 and Constraints: the lock and its wait stay in the callers, not in `internal/friction`.

**Findings:** none.

- **Step 1 can be carried out.** The `frictionengine` scan (D4) returns each note with its slug, so the step can list the slugs. The step already holds the hub friction lock while it copies (D4: "The lock covers … copying"), so the copy function needs no lock of its own. D2's function takes a source directory and a destination run subdirectory. Calling it per slug only needs a destination root, which the record leaves open but does not rule out. The attempt directory is fresh, so the function's leftover-temp removal there does nothing and blocks nothing.
- **Step 2 can be carried out.** `Land` already owns the wait, which polls like `acquireLandLock`, and the dobby takes the lock without waiting. Keeping both in the callers needs no import outside the leaf's allowed set: the standard library, `internal/logger`, `internal/stencil` and `internal/stencilstore`.

Two notes outside my lens:
- **Wording (consistency).** The new Constraints bullet says "the hub friction lock and its polling wait stay in its callers, `battenshed`'s `Land` and the dobby step". The dobby step never waits: D4 says it "takes the hub friction directory's lock without waiting". So "polling wait" fits `Land` only.
- **Not from this fix.** A copy that fails partway through the dobby step has no stated outcome. That gap existed before this round.

Further tool calls: none, and I created no throwaway repositories.
