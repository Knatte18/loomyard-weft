```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced everything that reads or describes the new `testOnlyCodeAllowed` entry for `internal/boardengine.planHoldWrite`.

**The affected set, per change**

The diff makes one change: an allowlist entry for `planHoldWrite` at `cmd/lym/testonlycode_linux_test.go:84`. These are the places that read or describe it:

- **The guard's matching and stale check**, `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (`cmd/lym/testonlycode_linux_test.go:115-130`). Covered. The key is in `&lt;directory&gt;.&lt;Func&gt;` form and `functionName` produces exactly `planHoldWrite`, so it matches the function the guard flagged. It won't go stale while `WriteHold` stays unreached from any main.
- **The allowlist's doc comment** (`cmd/lym/testonlycode_linux_test.go:69-78`), which defines what an entry may be. Not covered; see finding 1.
- **The `PATTERN-test-only-code` background**, Rule and Enforcement sections (`pattern/PATTERN-test-only-code.md`). Covered. Enforcement allows "the reason naming the tests it serves or what reaches it that the analysis cannot see", and the new reason names both `WriteHold` and "the same tests".
- **The existing `WriteHold` entry** (line 83). Covered. "For the same tests" refers to it, and its list of five packages matches the callers grep found: adoptcli, beamcli, orchcli, pairteardown and tendercli.
- **The precedent entry** `internal/proc.memoryCapCoversTreePlatform` (line 94). Covered. The new reason follows its wording.
- **The direct callers of `planHoldWrite`**: `holdwrite.go:65` in production and `ownerplan_test.go:656` in tests. No change needed in either.
- **Docs and stencils.** A search of `*.md` files found none that name `testOnlyCodeAllowed`, `planHoldWrite` or `memoryCapCoversTreePlatform`, so nothing there is left stale.
- **Declared PATTERN changes.** The directive declares none, so there is nothing to check under that rubric item.
- **Commit message 50659ff3e.** It says `planHoldWrite` "is reached only through WriteHold". That holds for every caller the guard's analysis sees. The other caller is `ownerplan_test.go:656`, a test the analysis doesn't count. It has no `Pattern-Departure:` trailer, and nothing in it needs one under this lens.

**Findings**

1. **LOW, consistency.** Location: `cmd/lym/testonlycode_linux_test.go:69-78`, the `testOnlyCodeAllowed` doc comment.
   - The comment allows two kinds of entry. One is a reference or helper that other packages' tests share, whose reason names those tests. The other is a temporary farm-part entry, whose reason names the part's slug.
   - The new entry is neither. Other packages' tests never call `planHoldWrite` directly; it is the unexported callee of an allowlisted function.
   - So the comment no longer describes every entry in the list. This gap already existed with the `memoryCapCoversTreePlatform` entry at line 94, and the diff adds a second case of it without describing that kind in the comment.
   - Evidence: `cmd/lym/testonlycode_linux_test.go:71-78` against lines 84 and 94.
   - Fix: add one line to the comment allowing an unexported callee of an allowlisted function, whose reason names the entry it serves.

**Tool calls**

- One grep of `*.md` files for `testOnlyCodeAllowed`, `memoryCapCoversTreePlatform` and `planHoldWrite`, to find docs or stencils naming the allowlist or its entries. My context held only the PATTERN background, not a search of the other docs.

I created no throwaway repositories.
