```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

Walked through these inputs:
- `merged T3 my note into epsilon`: `named` is `T3 my note`, the first field `T3` is a handle, and the slug read back is `my note`. A multi-word slug now survives, which fixes F3.
- `merged  slug into x` (the removed entry had no handle, so the writer's `%s %s` leaves two spaces): `TrimSpace` gives `slug`, and the first field `slug` is no handle, so the slug is kept whole.
- A removed entry that had no handle and a slug shaped like a handle, such as `b1`: it is misread as a handle and skipped by `continue` because `named` is empty. This is an unreachable edge, since the writer names the removed entry's handle whenever one exists.
- `!joined`: `named` can hold the whole part when no ` into ` was found, but the `continue` fires first, so nothing is appended.

F1 holds. `removed++` sits beside the `touched` append in the loop over `loaded`, so `case isMerge && removed > 0` names the upserted entry only when the merge removed something. A merge that removed nothing falls through to `case len(touched) == 1`. In the removed-entry loop, `isMerge` and `removed` agree with the parts that loop wrote.

F2 holds. `group(slug)` is now single-argument and `groups` is keyed by slug. Every caller passes a non-empty slug: the run loop passes `task.Slug`, and the event loop calls it only under `if slug != ""`. A no-slug event with a gone handle goes to `noEntry` with `open` true. In `TestComputeDigest`, events[6], handle `T4`, resolves through `slugOfHandle` to `delta` and still groups there, and events[8] stays in `noEntry` as `Other`. No test event names an unheld handle without a slug, so `wantNoEntry` is unchanged and the test still holds.

The fixer added no test, so there is no test to red-check against the defect. The existing merge row in `TestBoardWritesRecordEvents` still holds with `removed > 0`, because the merge there removes a note.

`go vet` showed no problem, and the gate passed (1221 passed, 0 failed).

Tool calls:
1. Read `internal/boardengine/handles.go` lines 50-80, for `ParseHandle`'s exact shape. Without it I could not check which slug-like first fields `isHandle` accepts.

I created no throwaway repositories.
