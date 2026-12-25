```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the functions and branches the diff changes.

**Cases run**

`stencilstore.ChangedPins`
- nil or empty pins: returns nil. Correct.
- Body equals its pin, or only the banner was restamped: skipped. Correct.
- Hand edit under an old stamp: stamp differs from the hash, `ByHand` true. Correct.
- Copy with no stamp or an unparseable one: `ByHand` true. Correct.
- Copy written by `writeStamped`: the stamp is the hash of the written body, `ByHand` false. Correct.
- Restamp of an edited copy whose body caught up with the shipped default: `ByHand` false after the restamp. Correct.
- Copy gone: content is nil, no stamp, `ByHand` true. Correct within the function, but see finding 1 for the whole process.
- Unreadable copy: wrapped error naming the stencil. Correct.
- Edited copy pinned at the start, then deleted by hand: wrong in the whole process, finding 1.

`loomCLI.warnChangedStencils`
- Pins read error, no pins, or compare error: logged where it is an error, returns nil. Correct.
- No changes: names nil and count 0, returns nil, so the envelope key stays absent. Correct.
- Only refreshed copies: names returned, no post. Correct.
- Mixed: one post with both counts. Correct.
- Post fails: warning logged, names still returned. Correct.
- `c.runID` other than self or the slug: pins are written under self only, so none are found and no notice is sent. The verb's `SelfRunID` therefore fits every notice sent. Correct.

`stencilsChangedNotice`
- (`pair`, 2, 1): argument order matches the format. Correct.

`startSuccessFields`
- Only its comment changed. The code is unchanged and correct.

`newChangedCmd`
- Aborted pre-run: returns before `loc()` is read, so no nil dereference. Correct.
- No argument, or two: refused by `ExactArgs(1)`. Correct.

`runChanged`
- Unknown slug: stat error, message with a way forward. Correct.
- Slug that is not a worktree, such as an empty string: the hub directory passes the stat, then `ResolveWorktree` returns "not a git repository". An error with exit 1, no wrong result. Correct.
- Anchor not recorded: the error passes through with its own remedy. Correct.
- Lock directory absent: `ReadJSON` reads without the lock. Correct.
- Pins file absent: refusal with a way forward. Correct.
- Pins file malformed: decode error, exit 1. Correct.
- Pins file `{}`: nil map, `changed` is `[]`, not null. Correct.
- Worktree on a subdirectory anchor: `ResolveWorktree` takes the recorded anchor, the same path the run wrote. Correct.
- Stencils directory: same hub, same `fabriclayout.StencilsDir` as the notice. Correct.

**Findings**

1. LOW, class `design`, `internal/stencilstore/pins.go:59` (also the `Long` text at `internal/stencilcli/changed.go:41-42`).
   Summary: a registered copy removed by hand is reported as lym's own change, or not at all, although the text says a removed copy is `by_hand: true`.
   - Trace: an operator deletes a board copy. The next `lym` command's root pre-run classifies it `StateAbsent`, which writes the shipped default in every mode (`internal/stencilstore/reconcile.go:233-234`, called through `cmd/lym/main.go:283` and `cmd/lym/stencilseed.go:113-189`). That happens before `loom start`, `loom resume` or `stencil changed` compares.
   - If the pinned body was the shipped default, the stencil is not reported. That is harmless, since the body is the same again.
   - If the pinned body was a hand edit, the reseeded copy differs from its pin but matches its own stamp. `ByHand` is false and no notice is sent, although a hand action caused the change.
   - The missing-copy branch gives `by_hand: true` only when the reseed did not run or failed, or for a name the registry no longer holds.
   - Fix: make the `Long` text and the `ByHand` and `ChangedPins` comments say that a removed copy lym has seeded again counts as lym's. No new state is needed.

No other wrong result, swallowed error or inconsistent state found.

**Tool calls**
- One: `state.ReadJSON`, `lock.TrackedFileLockPath`, `lock.AcquireReadLock` and `dotgit.FindRoot`. My context lacked how the pins read behaves with no lock directory, and how a slug that is no worktree root resolves.

No throwaway repository created.
