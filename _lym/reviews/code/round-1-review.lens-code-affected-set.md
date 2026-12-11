```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each changed symbol, behaviour and rule document, I checked whether everything that calls, reads or describes it is still right.

**Per-change set**

- `reedengine.SetRevivalFilter` → `SetRevival(filter, wrap)`:
  - All three callers moved to the new name: `internal/reedcli/cli.go:137`, `internal/areacli/inside.go:273` and `internal/battencli/wire.go:1376`. No reference to the old name is left in Go or markdown.
  - The package doc is updated at `internal/reedengine/doc.go:114-119`.
  - Not covered: the `reviveFilter` field comment at `internal/reedengine/lock.go:74` (F2).
- `revivalCmd` (new signature) and `launchRevivedLocked` (new):
  - Callers are `lifecycle.go:838` (Resume) and `strand.go:627` (the `--if-absent` relaunch); the test is `lock_test.go:47`. All three are covered.
  - The `--if-absent` relaunch is reached only through `reedcli/add.go:93-96`, which installs the wrap.
  - `Resume` is reached only from `reedcli/resume.go:38` and `battencli/wire.go:1397`, and both install the wrap.
  - The other `reedengine.New` callers never call Resume and never set IfAbsent, so nothing is missing for them.
- `shuttleengine.RevivalWrap` and `revivalLine` (new):
  - Callers are the three wirings above, documented at `internal/shuttleengine/doc.go:73-78`.
  - `doc.go:61` still says the opened session's end lines stay outside tenter. It describes a fresh launch and stays true there; lines 73-78 state the revival exception. Covered.
- `Runner.findTenter` → `tenterSeams.look()`:
  - Callers moved at `tenter.go` (`launchWithTenter`) and `tentingrestart.go:46`; no reference to the old name is left. Covered.
- `loadTentingConfig`, extracted from `CodeRunConfinement`: the behaviour and error text are unchanged, and the only callers are `CodeRunConfinement` and `RevivalWrap`. Covered.
- `tenting.Unwrap` (new):
  - The package doc line was added at `tenting.go:3`, the sole-parsers background got its bullet, and `TestUnwrap` exists.
  - One reader is not covered: `orchengine.StripRemoteControlArgument`, through `RevivalFilter`, still reads the same tenter-wrapped stored line, and it runs before `Unwrap` (F1).
- The order of rewrites on replay (filter on the stored, still-wrapped line, then unwrap and wrap):
  - The filter's existing test, `orchengine/revival_test.go:41`, uses unwrapped lines only.
  - Not covered (F1).
- `pattern/PATTERN-sole-parsers.md` bullet: it landed, and `PATTERN.md:50`'s summary needs no change. Its wording has a comma splice (F3).
- Stencils: none changed. Declared PATTERN changes: the directive declares none.
- Commit messages:
  - `07448855`'s `Root-Cause:` trailer names the defect the diff removes: a verbatim replay of a line the session itself can write.
  - Neither commit carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and neither needs one.

**Findings**

- **F1 — MEDIUM, design.** Location: `internal/reedengine/lock.go:99-107`, in the order of `revivalCmd`.
  - The orch filter still runs on the stored line while it is still tenter-wrapped. Its `--remote-control` regex then eats the closing quote of the `sh -c` argument.
  - `Unwrap` then sees an unclosed quote and returns the line unchanged. `lineInTenter` wraps the already-wrapped, broken line again, so a tented orch with `orch.remote_control` turned off never revives.
  - Evidence: the regex at `internal/orchengine/revival.go:14`, and the remote-control argument appended last at `claudeengine/command.go:382` and `:692`.
  - A Python run of the same pattern turns `... -c 'claude --resume '\''s1'\'' --remote-control '\''orch-x'\'''` into `... -c 'claude --resume '\''s1'\''`, with the closing quote gone.
  - The new `PATTERN-sole-parsers` bullet names `Unwrap` as the sole reader of this line, yet the regex reads the wrapped line before `Unwrap` does.
  - Fix: run the filter on the unwrapped line (unwrap, then filter, then wrap).
- **F2 — LOW, consistency.** Location: `internal/reedengine/lock.go:74`.
  - The `reviveFilter` field comment still says "nil replays it as stored". With a wrap installed, a nil filter no longer replays the stored line, because the wrap rewrites it. The `SetRevival` doc at lines 80-86 states the new behaviour.
- **F3 — NIT, consistency.** Location: `pattern/PATTERN-sole-parsers.md:32-33`.
  - The new bullet is a comma splice: "through `Unwrap`, `Confinement.Line` writes the shape it reads."
  - Fix: join the two clauses with a semicolon, or rephrase as "the shape `Confinement.Line` writes".

**Tool calls**

1. grep for every remaining reference to `SetRevivalFilter`, `findTenter`, `revivalCmd`, `RevivalFilter`, `RevivalWrap`, `Unwrap` and `launchRevivedLocked`, plus a read of `pattern/PATTERN-sole-parsers.md` and its `PATTERN.md` line. My context held the diff, but not a repository-wide search or the background file.
2. grep for stale "as stored" or "verbatim" replay docs and for other readers of the `tenter run` line shape. My context lacked any search of docs and comments outside the diff.

No throwaway repositories were created.
