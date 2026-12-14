```yaml
lens: code-affected-set
outcome: reported
```

Task: I reviewed what the diff's rewrite of the Destruction chokepoint bullet in `pattern/PATTERN-fabric-boundary.md` forces outside the lines it touches. I found one finding.

**Affected set, per change:**

- **Change 1: the gate now binds only the deletion of a path or a branch** (`pattern/PATTERN-fabric-boundary.md:104-107`).
  - `PATTERN.md`'s `PATTERN-fabric-boundary` line is covered. It never mentions the gate's checks, so it needs no edit, and the summary's claim about it holds.
  - The `internal/fabricengine/doc.go:45-54` package doc is not covered. It still says the destructive primitives include "a hard reset of a checkout" and that "Each executor there checks containment, ownership, dirtiness and force against live state". That is the same unconditional claim the diff narrowed.
  - `pattern/PATTERN-fabric-core.md:45-46` is not covered. It still says a destructive action runs only through `destroy.go`, "which checks containment, ownership, dirtiness and force against live state", with no scope and no ungated class.
  - `cmd/lym/destructiveguard_test.go` and `cmd/lym/rawgitmutation_test.go` cite the entry by name only and assert none of its wording, so they are covered.
  - `internal/planparser/exportname.go` and `vocabname.go` cite the entry name only, so they are covered.
  - No test, stencil or fixture asserts the changed prose, so that set is covered.
- **Change 2: the new bullet naming the ungated primitives and their guard list** (`pattern/PATTERN-fabric-boundary.md:124-136`).
  - The doc comments it says name each guard sit in `destroy.go`. Whether they do is the code-correctness and handler question, not this lens's.
  - The same two stale documents above describe destroy.go's executors as all gated, so they contradict the new bullet. This is the same gap as in change 1.
- **Declared PATTERN changes landed:** the directive declares none, so this raises nothing.
- **Commit messages and departures:** commit `43953b1078ab` carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and its body matches the diff. Nothing to raise.
- **Stencil wording:** the diff changes no stencil, so this does not apply.

**Findings:**

1. Severity LOW, class `consistency`.
   - Location: `internal/fabricengine/doc.go:53`, plus `pattern/PATTERN-fabric-core.md:45-46`.
   - Summary: two other rule texts still state the old unconditional claim that every executor in `destroy.go` checks containment, ownership, dirtiness and force. The diff narrowed that claim in the fabric-boundary background to path and branch deletions and added an ungated class of ref, index, worktree and git-dir-file primitives. They now contradict the changed entry and stay out of step with the code the diff set out to describe.
   - Evidence: `internal/fabricengine/doc.go:49-54` (the primitives list and the line "Each executor there checks containment, ownership, dirtiness and force against live state"), `pattern/PATTERN-fabric-core.md:45-46`, and the new text at `pattern/PATTERN-fabric-boundary.md:104-107,124-126`.
   - Fix: scope both sentences to path and branch deletions, or point them at the ungated class with its own guards, in the same diff.

I created no throwaway repository.

**Tool calls:**
1. A grep across the repository's `.md`, `.go` and `.yaml` files for other texts stating the gate's four checks or naming the Destruction chokepoint. The manifest held no reader of the changed wording outside the pattern file.
2. A read of `internal/fabricengine/doc.go:45-62`, `pattern/PATTERN-fabric-core.md:38-52` and a grep for Go citations of `PATTERN-fabric-boundary`. This confirmed the wording of the two hits from call 1 and showed whether any test asserts the entry's prose.
