# Open no console window for a root-driven beam's own worktree

A root-driven beam has no orch or dobby of its own, so nobody works in its reed session.
Its batten run opened a desktop terminal window there all the same.
The `Open-Window` row opened one when the run started,
and each resume of the run opened another whenever no terminal was attached, which is the case after the window is closed by hand.

A root-driven beam's own run now opens no window, at the row or at a resume.
`lym reed window` and `lym reed attach` still open one there on request.

## What changes

- `batten.open_window` reads as false for the run of a beam the board marks root-driven.
  The lookup is `rowSettings` in `internal/battencli/window.go`, which replaces the closure `wire` held.
  The row's entry gate and the resume's `reopenWindow` both read the switch through it, so one check covers both.
- The package doc of `internal/battenshed`, the comment of the key in its `template.yaml` and `docs/overview.md` state the exception.
- `internal/battencli/wire.go` shrinks, so its entry in the file-length ratchet is lowered to the new count.

`TestWire_OpensNoWindowForARootDrivenBeam` covers the gate and the resume.
Its self-driven case pins that such a beam still reads its own layers.

## Design decisions

- **The rule is fixed, not a new setting.**
  A `window_placement` value meaning "no window" would mix whether a window opens with where it is placed,
  and the beam's own file would carry that value on to its tasks.
- **It wins over a set `batten.open_window: true`.**
  That key is on by default and shared by every run, so a value in a layer says nothing about this beam.
- **The board is read at each lookup.**
  A beam that becomes self-driven while its run goes on gets its window at the next resume.
- **Tasks in the beam are unaffected.**
  Their windows still follow their own `batten.open_window` and `beam.window_placement`.
- `lym machine start` needed no change: it opens windows only for the worktrees it starts, and it leaves root-driven beams out.

## Merge danger

**Door:** two-way
**Blast radius:** batten
