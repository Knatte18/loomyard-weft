```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix's change set for agreement with its surroundings and the sets it had to cover.

**Sets I left unchecked**
- F6: I did not check whether `testmain.Main` fails a run at its end, for example on a leaked tmux server. `internal/testkit/testmain/main.go:281` speaks of "a test's leak", which suggests it might. If so, it is missing from the list.
- F7: I did not rerun the `StackLayers` caller search.
- F3: I did not rerun the `Geometry` search; the fixer's search in context covers it.

**Findings**

1. **MEDIUM: `pattern/PATTERN-single-repo-hub.md`, section "The pair lifecycle runs the two-repository paths".**
   The new text says a one-repository hub adds "two lifecycle branches" and differs "only by" the three things listed, but cleanup branches on the layout once more.
   - `PlainArchiveTagsOnOrigin` (`internal/fabricengine/cleanupremotewarp.go:306`) returns an empty list when the namespace is zero. It lists plain archive tags on origin only for a one-repository hub, as its comment says: "A two-repository hub, and a code store with no origin remote, list none."
   - `internal/fabricengine/housekeeping.go:535` also branches: it adds `origin/HEAD` to the board's reflog refs only in a two-repository hub. That is housekeeping rather than one of the verbs the rule lists, so it matters less.

2. **LOW: `pattern/PATTERN-config-layers.md`, the `bar`/`except` lists and the new `hubreconcile` bullet.**
   Another `TopLevelValue` read of the same kind is still outside every named stance.
   - `namedAccountLetters` (`internal/hubgeom/accountletters.go:105`) reads `beam.account` from the prime's and each beam's own files. It uses the values to refuse a `claude.account_letters` list that lacks a named letter.
   - It is not the per-task lookup, and the which-layer allowance covers only `StackLayers` and "never for the value it runs with".

3. **LOW: `pattern/PATTERN-fabric-core.md`, section "Tests".**
   The list that now reads "The exceptions are:" names the source guard `remoterefslock_test.go` but not the other one, `builderbudget_test.go`. The next bullet mentions its test, `TestEngineTests_StayWithinTheBuilderCallCap`, only as the holder of the cap.

The other sets agree with the change:
- **F1:** the search of `pattern`, `docs` and `internal/*/doc.go` found no other restatement of the constructor rule.
- **F2:** `fabricengine`, `loomengine` and `ideengine` are the only `*engine` packages that import `lymcwd`.
- **Twins:** no other "one lifecycle branch" or "resolve no cwd" claim depends on the changed text.

**Tool calls (6)**
1. Searched the kits for failures through receivers other than `t` and `tb`, and for `panic`, since the fixer's search covered only `t`, `tb` and `b`.
2. Searched for restatements of the changed sentences in `pattern`, `docs` and `doc.go` files, which my context lacked.
3. Searched fabric for layout branches, which no earlier search covered.
4. Searched for engines importing `lymcwd`, to check the "three engines" set.
5. Read `internal/hubgeom/accountletters.go:85-118`, a `TopLevelValue` caller seen only as a search line.
6. Ran one combined search for the context around the layout branches, the doc of `namedAccountLetters` and the exit paths of `testmain`.

I created no throwaway repositories.
