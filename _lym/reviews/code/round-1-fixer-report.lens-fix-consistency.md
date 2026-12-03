```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round-1 fix change set.

**LOW**: `internal/fabricengine/runners.go`, the new `(*runEnv).locationAt`. It duplicates the existing `(*AnchorChange).locationAt` (`internal/fabricengine/anchorchange.go:70`), which is still used at `anchorchange.go:552` (`source, slug := c.locationAt(c.from), …`).
- For an anchor change, `run` builds the env as `newRunEnv(nil, &c.pair, …)`, so both return the same layout.
- The junction-wire and workspace-regenerate runners moved to the env form. The unwire runner beside them still uses the change form, so the same "verb's layout at an anchor" helper now exists twice.

No other disagreement found in what I checked:
- No references to `UpdateRef`, `createArchiveTag`, `pushOnce` or `env.push` remain in `internal`, `cmd`, `docs` or `_lym/landing`.
- The `env.anchor` readers I saw match the "anchor-change kinds only" wording in `runEnv`, `doc.go` and `summary.md`.
- `env.location` is `&c.pair`, so the move from `c.pair` to `env.location` holds.
- The other `ActionPush` and `ActionRefDelete` emitters I listed set no `Path` or `Tracking` on their `Kind:` lines.

Not checked: whether a `PATTERN-gitrepo-client-boundary` prose entry describes the fetch guard that F4 widened. I had used all my tool calls.

Throwaway repositories created: none.

Tool calls:
1. Grepped for removed names (`UpdateRef`, `createArchiveTag`, `pushOnce`, `env.push`) across `internal`, `cmd`, `docs` and `_lym/landing`, because my context had no tree-wide search after the edits.
2. Grepped `locationAt`, the `AnchorChange` fields and the held-records ref sites, and read the `destroy.go` and `landing.go` headers, because the remaining users and headers were not in context.
3. Read `AnchorChange.locationAt` and the construction of the change, and grepped the `env.anchor` readers, because neither was shown in its current form.
4. Grepped for remaining `PathTracked`, `Open`, `WriteOrigin` and `OriginParentHoldsTaskWork` calls, to look for unchanged twins of the F7 changes.
5. Read the `pushJob` doc and the `doc.go` registry section, and grepped the `ActionPush` and `ActionRefDelete` emitters, because I needed their current text together.
6. Read `AnchorChange.run`, `newRunEnv`, the `destroy.go` anchor runner and `MarkBeam`, to confirm which layout the env carries.
