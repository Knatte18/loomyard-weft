```yaml
lens: fix-code-consistency
outcome: reported
```

Lens: fix-code-consistency (agreement of the change set with its sibling markers, docs and sets).

Findings: no findings.

Sets I rechecked:
- **F2 and F3, markers.**
  - A grep of every `lym:only` marker in the repository finds no marker still reading plain `parent-align finalize`, apart from the four `internal/gatecli` farm-rig tests.
  - Those four read `parent-align finalize upkeep`, and `pattern/PATTERN-test-speed.md:182` documents them as unchanged. This is intended.
  - `docs/research/` still mentions the old marker, but those files are dated study records, so I left them alone.
- **F2, marker keys.** The `TestCLIForm_EveryCommand` and `TestOverview_RealFilePassesCheck` markers name every key in `internal/gateslot/template.yaml:44-56` (card, batch, webster, parent-align, finalize, adopt, webster-fix, darn-write, code-burler-fix, harden-live, harden-burler-fix, pr-review) plus `darn-guards`. Only `upkeep` is left out, as the review says.
- **F3, documentation.**
  - The new `darn-guards` row in the key table (`pattern/PATTERN-test-speed.md:64`) agrees with the template comment at `template.yaml:28`.
  - The rewritten bullet at `PATTERN-test-speed.md:173` and the new bullet at line 180 agree with the markers.

Calls made:
1. `grep` of `lym:only` markers in `*.go`, and of `parent-align finalize` in `*.md`, `*.yaml` and `*.go`. My context lacked the whole-repository marker set.
2. `sed -n 30,70p internal/gateslot/template.yaml`, plus a `grep` for `darn-guards` in the template and the PATTERN files. This was to check the declared key set against the marker and the docs.

I created no throwaway repositories.
