```yaml
lens: code-scope
outcome: reported
```

I reviewed the diff through the code-scope lens. That means mapping each change in the diff to the goal points of the board entry under `## Goal`. The decision record has no `Added after Discussion` entries.

**Goal points (decisions)**
- **G1.** The worktree-clean check stops counting lym's own `.lym/` as an uncommitted code change, so a freshly stepped run passes Preflight with no human step.
- **G2.** The same applies to "the other lym-owned directories". The board entry's words are: "have the worktree-clean check ignore `.lym/` (and the other lym-owned directories), or make lym ensure they are ignored in the worktree before the check runs."
- **G3.** If such a directory can be untracked in some setup, the refusal names that cause and its fix instead of the generic code-changes advice.

**Changes**
- **C1.** `internal/fabricengine/warpclean.go:25-26`: `Clean` passes `exemptPathspec(l.AnchorRel, fabriclayout.StructuralNeverCommittedDirs())` to the code-side status. This builds G1.
- **C2.** `internal/fabricengine/warpclean.go:17-18`: the `Clean` doc comment is extended. This is forced by C1.
- **C3.** `internal/preflight/doc.go:23`: the package contract gains a line saying the code side skips `.lym`. This is forced by C1.
- **C4.** `internal/preflight/preflight_integration_test.go:449-478,676-681,725`: the new `assertCodeSideDotLymIsExempt`, called at the root anchor and at a subpath anchor. This is forced by C1 as its regression test.

**Per goal point**
- **G1** is built by C1, with C2, C3 and C4 forced by it.
- **G2** is built only in part. C1 exempts only `StructuralNeverCommittedDirs`, which is `.lym` alone (`internal/fabriclayout/structuraldirs.go:22-24`). No change covers the other lym-owned entries on the code side.
- **G3** is met for `.lym` only: C1 removes the cause, so that refusal can no longer fire for `.lym`. For the other lym-owned entries, no change touches the refusal, so they still get the generic advice.

No change in the diff is unrequested scope, and no commit carries a `Pattern-Departure:` trailer.

**Findings**

1. **MEDIUM, class `scope`.** Location: `internal/fabricengine/warpclean.go:25`.
   - **Summary:** G2 is only partly built. The code side exempts `.lym` alone, while the board entry asks for `.lym` "and the other lym-owned directories". The other lym-owned code-side entries still count as code changes when their exclude line is missing, and the refusal for them still gives the generic advice that G3 asks to replace.
   - **Those entries:** the `_lym` junction, the `.scratch` link, the configured pathspec junctions such as the test fixture's `_extra`, and the `fabric.warp_exclude` paths.
   - **They depend on the same exclude file:**
     - The junction lines are written by `seedGitExclude` (`internal/fabricengine/junction.go:488-498`) and removed by `unseedGitExclude` (`junction.go:412-443`).
     - The `.scratch` line is handled by `seedScratchLinkExclude` and `unseedScratchExclude` (`internal/fabricengine/scratchlink.go:84-115`).
     - The `fabric.warp_exclude` lines are written by `seedWarpExcludeLines` (`internal/fabricengine/warpexclude.go:20-34`).
   - **The writer's reason for leaving `_lym` counted:** `_lym/landing/summary.md` says "a tracked `_lym` on the code side would be a real change". That covers only a tracked `_lym`, not an untracked link whose exclude line is gone. It says nothing about `.scratch`, the pathspec junctions or the `warp_exclude` paths.
   - **Fix:** do one of the following.
     - Extend the code-side exemption to the lym-owned link names at the anchor, such as `.scratch` and the wired junction names, keeping a tracked change under `_lym` counted.
     - Or have Preflight re-seed the exclude lines before the check runs, the board entry's second option.
     - Or, for each entry left counted, make the refusal name the missing exclude line and its fix, per G3.

I made no tool calls and created no throwaway repositories.
