```yaml
lens: code-correctness
outcome: reported
```

I worked the code-correctness lens over every function and branch the diff adds or changes.

**Each branch, the case I ran, and the result**

`madeWorktreeAnchorRel` (`internal/lymcwd/lymcwd.go:228-252`):
1. **Own marker unreadable or invalid:** the error comes back naming the file. Correct.
2. **Own marker found:** its anchor comes back. Correct.
3. **Prime resolving itself with no marker** (hub mid-clone, prime named `loomyard` in `loomyard-LYMHUB`): returns `"."`. Correct.
4. **Prime marker unreadable:** the error comes back. Correct.
5. **Prime marker absent or `"."`:** returns `"."`. Correct.
6. **Pair `fresh` checked out before its marker, prime at `backend`:** refused with `ErrAnchorNotRecorded`. Correct.
7. **name `_bolt`, the hub's Bolt checkout, prime at a subdirectory:** `_bolt` is a git root, and `_bolt/.git` exists. No `_bolt-weft` records sibling exists. So `readRecordedAnchor(hub, "_bolt")` finds nothing, and the prime branch refuses it. Wrong: the Bolt checkout is no pair and now never resolves on such a hub. See F1.
8. **Marker file present but blank:** `readRecordedAnchor` returns `found=false`, and the error text says the marker "is absent". Misreported. See F3.
9. **Hub that still carries the older `-HUB` suffix:** `TrimSuffix` leaves `repo-HUB`, a prime name that does not exist. `primeFound` is false, so the result is `"."`. The fix silently never applies there. See F4.
10. **Linked worktree outside any hub:** the prime name comes from the parent directory, finds no marker, and the result is `"."`. Correct.
11. **Records sibling `x-weft` whose code worktree `x` is gone:** `ownerOfRecordsSibling` returns `x-weft` unchanged, so the read goes to `x-weft-weft/.lym-anchor`, which is absent. It is refused where it got `"."` before. Removal deletes the code worktree first (`internal/fabriccore/removal.go:316` before the `removalSibling` call at `:325`), so this state occurs between the two removals. See F5.
12. **Error message for a code worktree whose records sibling never got made** (a create killed after the code checkout): the way forward tells the reader to write the marker into the sibling and commit it there with `git -C <sibling>`. That directory does not exist, so the way forward cannot be run. See F2.

`resolveCore` and `resolveTolerant` (the call-site swaps): each passes the error straight up. Correct. In `resolveTolerant`, the refusal fires before the within-anchor check, so a records-sibling cwd is refused too. Correct.

`lymcwd_test.go` subtest "unrecorded worktree on a subdirectory-anchored hub": it runs all four resolvers on `freshDir`, then resolves once the marker is written. The assertions match the stated behaviour. Correct.

**Findings**

- **F1 — BLOCKING, design.** Location: `internal/lymcwd/lymcwd.go:236-251`. Every resolver now refuses the hub's `_bolt` checkout on a subdirectory-anchored hub, and the message tells the reader to write `_bolt-weft/.lym-anchor`.
  - Evidence: `internal/reedcli/barpush.go:79` and `internal/gatecli/farmthrottle.go:442` both call `lymcwd.ResolveWorktree(fabriclayout.BoltDir(hubPath))`. On such a hub the bar's tenting switch disappears for good, and the farm field loses the gate host.
  - `internal/fabriccli/fabric.go:483-494`: from a cwd in `_bolt`, the fallback `ResolveWorktree` now fails too. The anchor error replaces the specific Bolt refusal at `internal/fabricengine/fabric.go:144-146`.

- **F2 — MEDIUM, design.** Location: `internal/lymcwd/lymcwd.go:247-251`. For a code worktree with no records sibling (a create killed partway, or a sibling removed), the way forward cannot be run and names no removal. That pair also stops being detected as incomplete:
  - `internal/fabricengine/codeworktrees.go:60-64`: `PairCompleteAt` errors before `PairComplete` can report the missing sibling (`internal/fabricengine/fabric.go:163-166`).
  - `internal/hubreconcile/walk.go:427-430`: through `passOverOrFail` at `:646-652`, the hub-wide walk fails where it used to skip the incomplete pair.
  - `internal/battencli/wire.go:301-303`: a re-entered create errors where it used to give its incomplete-pair refusal.
  - `internal/battencli/leftoverpairs.go:58-61` and `internal/pairteardown/leftover.go:113-116`: the pair is skipped, so cleanup never lists it.
  - `internal/pairteardown/teardown.go:857-858`: `taskLocation` fails, and every probe built on it fails with it.

- **F3 — LOW, design.** Location: `internal/lymcwd/lymcwd.go:248`. A marker that is present but blank is reported as "absent". `readRecordedAnchor` folds blank into not-found (`internal/lymcwd/anchor.go:186-198`), so the cause the message names is wrong.

- **F4 — LOW, design.** Location: `internal/lymcwd/lymcwd.go:236`. On a hub still carrying the older suffix, deriving the prime name with `TrimSuffix(hubSuffix)` names no worktree, so the guard is silently off. The package doc says such hubs still resolve (`internal/lymcwd/lymcwd.go:14-16`).

- **F5 — LOW, design.** Location: `internal/lymcwd/lymcwd.go:176-177` with `:228-251`. While a removal runs, a records sibling whose code worktree is already removed is refused with a message about a `<name>-weft-weft` marker. Before the diff it resolved to `"."`. The order is shown at `internal/fabriccore/removal.go:316,325`.

I created no throwaway repository.

Tool calls:
- `ls _bolt/.git` and a scan of the hub for a Bolt records sibling: the manifest did not show whether `_bolt` is a git root without a records sibling.
