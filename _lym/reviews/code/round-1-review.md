---
verdict: APPROVED
---

The diff makes the change the board entry asks for, and no finding stands.

## Focus verdicts

- **Automatic window paths.**
  Batten opens a window automatically in two places: the `Open-Window` row's entry gate and `reopenWindow` on a resume.
  Both read `batten.open_window` through `Env.Setting`, which `rowSettings` now answers, so both skip a root-driven beam.
  `lym machine start` opens windows only for the worktrees it starts, and `dobbyengine.OwnedWorktrees` leaves root-driven beams out.
  `lym reed window` and `lym reed attach` do not read the switch and still work there.
- **Definition of root-driven.**
  `hubgeom.RootDriven` reads the mark `lym beam create` records, the definition the pawl wiring also uses.
  The lookup is by the run's own slug, so a self-driven beam and a task inside a root-driven beam read their own layers as before.
  `beam.window_placement` decides only where a window goes, and no placement code changed.
- **Tests.**
  `TestWire_OpensNoWindowForARootDrivenBeam` drives the gate and the resume over a wired run.
  Its root-driven case would fail without the fix: the old lookup located the absent worktree and returned an error.
  The self-driven case pins that such a beam still reads its layers.
  No new test covers an explicit `lym reed window`; the diff does not touch that path, so this is no finding.
  The `TestWire_`, `TestBattenPreRun_` and config tests of `internal/battencli` and `internal/battenshed` passed at tier0.
- **Template and docs.**
  The template comment, the package doc and `docs/overview.md` agree with the code, and the default stays `true`.
- **File length.**
  The `wire.go` entry went down from 1772 to 1764, the file's line count, as `PATTERN-file-length` requires. Nothing was loosened.
- **Scope.**
  Skipping the window is the first of the two ways the board entry offers.
  The commit carries a `Root-Cause:` trailer that names the lookup the diff replaces.

## Rejected

- `lens:code-correctness` F1, a resume after the beam's landing can open a window, since `hubgeom.RootDriven` answers false for a done entry: the path is real but needs origin to fail between the pass's catch-up and its reconcile. With origin reachable, `resumeRefusal` refuses the ended entry before `reopenWindow` runs. The cost is one window on a pair about to be torn down, which does not justify a second definition of root-driven beside the shared one.
- `lens:code-affected-set` 1, the skipped row records `batten.open_window = false` while the layers may hold `true`: the reason reports the value the gate read, and the key's template comment, the package doc and the overview state the exception. Naming the rule there would change the gate's contract for every recipe.
- `handler`, the `two-way` door and the missing config reinterpretation, since a set `batten.open_window: true` no longer opens a window for a root-driven beam: the board entry asks for that exception, and the value keeps its meaning for every other run. No stored value is rewritten, so a revert of the commit undoes the effect in full.
