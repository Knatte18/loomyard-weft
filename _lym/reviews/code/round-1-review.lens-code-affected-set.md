```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens on the llmkit `Claude` signature change and the rewrite of `TestClaude`.

**Per change, the set I found:**

1. **`llmkit.Claude` now takes `testing.TB` instead of `*testing.T`** (`internal/testkit/llmkit/llmkit.go:17`)
   - **Callers:** 20 call sites under `internal/` and in `internal/areacli`, all passing a test's `t` (`*testing.T`). All of them still compile because `*testing.T` satisfies `testing.TB`. Covered.
   - **Rule tests:** `cmd/lym/llmtier_test.go` matches llmkit by its import path and its `exec.LookPath` call shapes, never by `Claude`'s signature. Not affected; covered.
   - **Rule docs:** `pattern/PATTERN-test-speed.md:101-112` and `pattern/PATTERN-test-isolation.md:189,208` name llmkit only by its import path, its `os/exec` exemption and "calls `llmkit.Claude`". They do not state the parameter type. Still accurate.
   - **Doc comments:** the package doc and `Claude`'s doc never name the parameter type. Still accurate.

2. **`Claude`'s skip message, read by the gate's tool-skip check** (`llmkit.go:24` and `internal/gatecli/counters.go:451`)
   - The message is unchanged, so a real skip for a missing `claude` still reads as a missing program, as the Done-when line asks. The check itself is untouched. Covered.

3. **The `TestClaude/neither_skips/inner` subtest is gone, along with its skip event**
   - No doc, fixture or test outside the package names `neither_skips`, `neither skips` or the inner subtest. The only "neither skips" hit is unrelated prose at `internal/shuttleengine/spec.go:187`. The name appears only in the board entry's trace. Covered.

4. **New `skipRecorder` and `claudeRecordingSkip`** (in `llmkit_test.go`)
   - **PATTERN-test-only-code:** both live in a `_test.go` file. Covered.
   - **PATTERN-test-stand-ins:** `testing.TB` belongs to the standard library, not to a repository module. The recorder imitates only the stdlib's skip, which ends the goroutine. Covered.
   - **PATTERN-test-speed llmkit rules:** the file adds only the `fmt` and `runtime` imports and uses no `os/exec` identifier. Covered.

5. **Rubric checks on the commit and PATTERN**
   - **Commit messages and departures:** one commit, `b3efab955`. It has a `Root-Cause:` trailer and no `Pattern-Departure:` trailer, and no departure is needed.
   - **Declared PATTERN changes:** the directive declares none, and the diff touches neither `PATTERN.md` nor `pattern/`. Nothing to land.
   - **Loosened checks:** none. The old boolean skipped check became an exact match on the skip reason, which is stricter.
   - **Stencil wording:** the diff touches no stencil.

**Findings:** none.

**Tool calls:**
1. Grep of `.md`, `.go`, `.yaml` and `.tmpl` files for `neither_skips`, `TestClaude` and old-signature references. My context had only the `llmkit.Claude` Go call sites, not docs or fixtures.
2. Grep for `.md` files naming llmkit. I needed the list of rule and doc files that describe the kit.
3. Grep of llmkit lines in `pattern/PATTERN-test-isolation.md` and `pattern/PATTERN-test-speed.md`. I had not read those two background files before.

I created no throwaway repositories.
