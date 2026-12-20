```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to a goal point of the decision record and each goal point to the changes that build it.

**Decisions** (decision record alone: the board entry's `## Goal`, `What to do`; the record has no `Added after Discussion` entries)
- **G1:** "Find what holds the Bolt checkout lock for that long."
- **G2:** "Read `heddle.json` without that lock if possible, or retry before launching a session without the entries."

**Per change**
- **C1, lock-free first read with a locked fallback.** The change spans `internal/heddleengine/render.go` `read`, `shipped.go` `ReadLayers`/`readLayers`, `store.go` `Load`/`loadFile` with its `whole` result, and `override.go` `LoadOverrides`. It traces to G2's first branch, "read without that lock if possible".
- **C2, test updates.** `internal/heddleengine/render_test.go` renames and extends `HeldBoltLockFailsOnlyARenderWhoseStoreIsNotWhole`. `internal/heddlecli/cli_integration_test.go` renames the CLI step to `RenderRefusesWhileTheBoltLockIsHeldOverAnAbsentStore` and removes `heddle.json` first. C1 forces both edits, because the old held-lock tests no longer hold over a whole store.
- No change in the diff lacks a trace. No `Pattern-Departure:` trailer is present, and none is needed.

**Per decision**
- **G1:** no change builds it.
- **G2:** C1 builds it, in part (C2 is forced).

**Findings**

1. MEDIUM · scope · `internal/heddleengine/render.go:185` (`Renderer.read`)
   - **Summary:** G1 asks to find what holds the Bolt checkout lock for that long. The diff does nothing toward it: it doesn't identify the holder, log it, or name it in the refusal.
   - **Evidence:** the decision record's `## Goal` (`_lym/discussion/decision-record.md:24`) says "Find what holds the Bolt checkout lock for that long." The change description (`_lym/landing/summary.md:21-22`) declines it: "The holder of the lock is not named … the launch no longer depends on which writer it was." The refusal at `render.go:202` still names only the wait.
   - **Why it still matters:** the locked fallback still waits, so a long-held lock still drops entries there. Finding 2 covers that.

2. MEDIUM · scope · `internal/heddleengine/render.go:186`, `internal/heddleengine/store.go:206-207,216`
   - **Summary:** G2 is built only in part. The lock-free read is kept only when every store file loaded is present and not blank. A hub with no `heddle.json` (no repository entry yet) still waits on the Bolt lock on every launch. So does a hub with `heddle.lym_override` set and no override file (`shipped.go:203-208`). In those states the issue's failure is still open.
   - **Both branches unbuilt:** neither branch of G2 is built for these states. The lock-free read isn't kept, and no retry was added before a launch proceeds without its entries (`cmd/lym/passagereader.go:21-22,39-41` is unchanged).
   - **Evidence:** `loadFile` returns `Store{}, false, nil` on `os.ErrNotExist` (`store.go:206-207`). `read` falls through to `lock.AcquireWriteLockWithin` (`render.go:197-202`). `_lym/landing/summary.md:20` admits it: "A hub with no `heddle.json` still reads under the lock, as before."

Tool calls: none. My context already held every file this lens needed. I created no throwaway repository.
