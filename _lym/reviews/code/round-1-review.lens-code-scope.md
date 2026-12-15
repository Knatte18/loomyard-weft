```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the decisions that ask for it (lens code-scope).

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries, so these are the board entry's goal points.

| Decision | Built by |
|---|---|
| G1: lym opens no console window for a root-driven beam's own worktree | C1, covering both automatic paths: the `Open-Window` gate and `reopenWindow`. `lym machine start` already leaves root-driven beams out, through `OwnedWorktrees`. |
| G2: the operator still gets a window with `lym reed window` or `lym reed attach` | No change needed. `internal/reedcli/window.go` never reads `batten.open_window`, and the diff leaves it alone. |
| G3: the beam's tasks' windows follow their own placement | No change needed. C1 keys on the run's own slug, so a task's run reads its own layers. Placement code is untouched. |
| G4 (idea): skip the automatic window, or add a `window_placement` value | C1 takes the first alternative. The second is an offered "or", so leaving it out is no gap. |

**Changes**

| Change | Traces to |
|---|---|
| C1: `rowSettings` in `window.go`, and its call in `wire.go` | G1 |
| C2: the `openWindowKey` constant, also used in `reopenWindow` | Forced by C1, which adds a second use of the key name (PATTERN-code-conventions, named constants) |
| C3: the closure's move from `wire.go` to `window.go` | Forced by C1, since `wire.go` is on the file-length ratchet and may only shrink |
| C4: the `wire.go` ratchet entry, 1772 to 1764 | Forced by C3. PATTERN-file-length requires lowering the entry, and the file has 1764 lines. It tightens the limit. |
| C5: `TestWire_OpensNoWindowForARootDrivenBeam` and its file header | Forced by C1, as its test |
| C6: `battenshed/doc.go`, the `template.yaml` comment and `docs/overview.md` | Forced by C1, which made their text on `batten.open_window` stale. The template's value stays `true`, so no default changes. |

The switch also wins over an explicit `batten.open_window: true`. G1 licenses that, because it names only the two reed verbs as exceptions.

No change is untraced, no decision is left unbuilt, and no `Pattern-Departure:` trailer is needed.

**Findings:** none.

**Tool calls:** none. No throwaway repository was created.
