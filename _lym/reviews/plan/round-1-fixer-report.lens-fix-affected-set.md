```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens. I reran the searches behind F1, F3 and F6, and the other findings have no set premise. F1 and F3 hold. F6 has one LOW gap.

**LOW — F6, card 5 Intent (`refuseLayout` takes the server's dev directory).**
- `grep refuseLayout` finds two call sites, both in `internal/hubview/pages.go`: line 271 in `serveLayout` and line 363 in `serveStylesheet`.
- `refuseLayout` at line 232 takes only `(w, hub)`, so both callers have to pass the dev directory once its signature changes.
- Card 5's **Edit:** list names `internal/hubview#refuseLayout` but neither `serveLayout` nor `serveStylesheet`.
- The Intent does say both are reached in dev mode, so the gap is a missing glyph, not a missing behaviour.
- I did not check whether those callers can reach the dev directory.

**F1 — covered.**
- Production `.go` files that still name `lym board serve` are `internal/boardcli/serveopen.go` and the `internal/boardserve/*` files.
- All `boardserve` files go in card 6.
- In `serveopen.go`, line 68 (`serveCommand`) and line 317 (`spawnServer`) go with their deleted functions.
- Only the line 1 header survives, and the fix covers it.

**F3 — covered.** The Move group lists both files, `layoutseams.go` and `foreignhub.go`. Nothing else in `internal/boardcli` is named for a move.

No throwaway repository created.

Tool calls:
1. Bash: `grep` for `board serve` and `refuseLayout` in the production `.go` files, because my context had no search of the code.
2. Grep on the plan directory: refused, the tool is unavailable, and I did not retry it. I did not search the plan files for other mentions.
