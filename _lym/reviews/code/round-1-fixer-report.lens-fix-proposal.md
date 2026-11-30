```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out as proposed. I found two problems.

1. **MEDIUM**: `_lym/landing/summary.md`, `## Merge danger`, "A revert leaves them in the file, and an older binary ignores them and drops them on its next write." (F4's proposed prose)
   - "Drops them" is false. An older binary keeps `homeName` and `homeNumber`.
   - On `main`, `internal/kwinplace/places.go:155` writes the file through `state.UpdateJSON`.
   - `main:internal/state/doc.go` says "Every write keeps each key of the file it replaces that the record's Go type does not declare, so a record a newer binary wrote loses nothing when an older one rewrites it."
   - `keepUnknownInMap` merges each surviving map value, so the keys on each `Entry` survive.
   - The consequence differs too. The kept `homeName` and `homeNumber` can go stale when the older binary rehomes a window. A re-landed newer binary would then use them once the home id is gone.
   - `**Door:** one-way` itself stands, as a record format another binary reads.

2. **LOW**: F1's proposal to keep the `run.created` guard in `placeLocked` unchanged, together with the new fall-through `Create` at the end of `Plan`.
   - `placeWindow` releases the placement lock after the create returns `again`, and takes it again before replanning.
   - If other placements fill the new desktop in between, `Plan` returns `Create` again. The guard then fails with `KWin did not create the desktops …`, which is not retried.
   - The window stays on the active desktop, and the message is wrong, since KWin did create the desktop.
   - This needs as many waiting placements as one desktop's capacity to get the lock first: three on a 1920x1080 screen at default tiles, one on a one-zone screen. A `lym machine start` with every desktop full is where that could happen.
   - Before this change, only the "next past the last desktop" and gone-home creates could hit it. Every full-desktop run now can.

I found no concrete case against the other as-proposed fixes (F5, F6, F10, F11, F12, F13, F14, F15, F17, F18, F19, F21).

Tool calls (2 of 6):
- grep of `internal/state/*.go` for unknown-key handling: my context did not show how `state` writes treat undeclared keys.
- `git` reads of `main`'s `internal/state` and `places.go`: my context did not show the older binary's code.
