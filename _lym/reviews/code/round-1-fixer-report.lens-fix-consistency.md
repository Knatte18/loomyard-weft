```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix set for consistency with its surroundings (lens fix-consistency).

**Findings**

1. **LOW** — `internal/fabricengine/doc.go:750`, the replaced sentence "A real-repository test here pins a git effect, a flow, a guard, a lock or an interleaving, never a rule a core row decides."
   - The text after `// ` runs about 123 characters. The prose rule keeps a line under 120 and says to break at a clause boundary.
   - Evidence: counting the text by clause gives 33, 47, 55, 64, 91 and 123.
   - The reviewer's proposed text carries the same length, so the fixer copied it as proposed. A break before `, never a rule a core row decides` fixes it.

2. **LOW** — `pattern/PATTERN-fabric-core.md:73`, "`internal/fabricengine` holds one test per action kind and one seam test per flow shape", left unchanged.
   - It is the twin of the `doc.go` sentence and the cap-test header that F4 corrected as false.
   - `PATTERN-fabric-core.md` still states the shape as fact, so `doc.go` and the `PATTERN` entry now disagree.
   - The review did not name this line. It falls under the F4 premise, so the fixer should align it, for example by saying the engine holds a test per git effect, flow, guard, lock or interleaving.

3. **LOW** — `PATTERN-fabric-core.md` line 76, "a new git effect extends the engine's existing test of its action kind or flow shape".
   - It matches the unchanged wording of the cap test's failure message, so the two agree.
   - It is worth keeping in step with finding 2 if that line is reworded.

I checked these and found no problem:
- The `builderCallCap` value of 2035 matches the gate's reported count.
- The `summary.md` figures of 473 tests, 2,035 calls and 3,065 and 356 lines agree with the commands the fixer ran.
- The restored tests' header comments agree with their files.

**Tool calls**
1. `grep` for "one per action kind", "per flow shape" and "2,026" across `pattern`, the `fabricengine` Go files and `_lym/landing`, plus `git diff` of `pattern/PATTERN-fabric-core.md`. I used it to find stale twins of the changed claims, which my context lacked.
