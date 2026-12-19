```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency lens: I checked whether the round-2 change set still agrees with the sibling decisions, criteria and cross-references it touches.

no findings

Checked against each change:
- **D2 `sheddriver` wake-restart move.**
  - It fits Scope's "Production code ... only where a rule moves into a pure function (D2)".
  - It fits D1's "few or no rule moves" for `sheddriver`.
  - It fits D2's staging and error-as-value rules ("the `CompletedWake` read stays in the facts step, on its branch").
  - It fits the ratchet clause that names `internal/sheddriver/drive.go`.
  - `wakeRestartGap` is declared in `internal/sheddriver/driverules.go:27`, not in `drive.go`, which the wait-file list names (`cmd/lym/daemonwakeups_test.go:40`). So the move carries no constant out of a listed file, and D2's bound and the Review: D2 criterion still hold.
- **D4 `loomshed` `tier1` diff cases.** The D2 `loomshed` family ("the red-first verdict per label, record and exit code") and the following sentence ("the per-label verdict, record and exit-code cases move to D2's `tier0` rows") still agree, since the two diff cases are neither.
- **D4 `sheddriver` flow rows, `Wait` excepted.** The D4 acceptance criterion was changed to match: it now names the wait record, pause hold and hand-over order rows, with `Wait` excepted. The network-wait row wires `Wait`, which agrees with `PATTERN-shed-driver` lines 45-46. D5's "past one row per branch" deletion now has these rows to cite.
- **D7 figures file and `--no-carry`.**
  - The Notes bullet was updated to name `_lym/landing/test-cut-figures.md`.
  - The Review: D7 criterion still reads the figures from the change description, which `Describe` fills from that file.
  - D7's measured-after-start rule, its carried-record sentence and its fallback paragraph still apply alongside `--no-carry`.
  - D6's after-figure comparison uses the same call.
- **D6 fragment join.** The `;` join makes line 155 part of the sentence before it, which settles prior F6's note.

No throwaway repositories created; no further tool calls made.
