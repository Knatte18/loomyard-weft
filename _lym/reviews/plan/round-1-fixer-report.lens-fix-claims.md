```yaml
lens: fix-claims
outcome: reported
```

Checked the fix's claims against the code at HEAD; two do not hold and one wording is perishable.

1. **MEDIUM**, `21-scans-walk-the-module.md`, new paragraph "Every other such walk keeps its lines: ... or its line names no lym owner that has a module counterpart."
   - **Claim is false for the tier tags scan.** `TestTierTags_OneTierPerTestFile` walks with no Roots (`cmd/lym/tiertags_test.go:27`) and prints `tierlint.FileFailure` lines (`:28`).
   - **Those lines name `tiergate.Require`,** which has the counterpart `tiercheck.Require` (`internal/tierlint/lint.go:107,109,118`).
   - **`WayForward` does not reach this output.** The test's message is only the `PATTERN-test-speed violated:` header plus the lines (`tiertags_test.go:35`), so card 1's addition to `WayForward` does not cover it.
   - **A module test file can trigger it,** for example by having a test with no tier call.

2. **LOW**, same paragraph: "`grep -rn 'scankit.Walk(t, scankit.Options{' ... | grep -v 'Roots:'` finds these walks."
   - **The grep misses unrooted walks that pass an `opts` variable:** bare temp, links, tmux isolation, nocgo, LLM tier and interactive spawn (`scankit.Walk(t, opts, ...)`).
   - **It also lists rooted walks** whose `Roots:` sits on a later line (`agentmessaging_test.go:169,183`, `removedverbs_test.go:81`, `lymcwd/enforcement_test.go:575`).
   - **The next sentences depend on those missed walks:** the temp directory, link and test main lines come from them.

3. **LOW**, `11-state-handed-in.md`: "The new package's doc names it as lym's resolver of the state directory it hands to the packages being moved".
   - "Being moved" would put wording in `doc.go` that goes stale after cards 14 and 15. The review's wording was "the moved packages".

The other added claims hold: the constants and `After` edges, the hermetic failure line, the `spawn.Run` rule for callers inside the module, the `NestedModules` call order, and the added bound on card 22.

Tool calls:
- `grep` on `internal/tierlint/tierlint.go`: tier lint failure texts were not in context; the file does not exist.
- `grep` over `internal/tierlint` and `cmd/lym/tiertags_test.go`: the same texts, and whether the test appends `WayForward`.

I created no throwaway repositories.
