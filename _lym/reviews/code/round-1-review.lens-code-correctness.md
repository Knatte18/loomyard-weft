```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes with concrete inputs.

**Functions and branches, the case I ran, and the result**

- `haltnote.fenceFor`
  - `""` gives three backticks. Correct.
  - ``"a``b"`` has a longest run of 2 and gives three. Correct.
  - ``"```yaml\n…\n```"`` gives four. Correct.
  - ``"x ````"`` gives five. Correct.
- `haltnote.isFenceLine`
  - `""` and two backticks are false.
  - Three backticks and four backticks are true.
  - Three backticks followed by `"\r"` is false.
  - All correct.
- `haltnote.cutReason`
  - On the test note, which renders with a four-backtick fence around a report holding a three-backtick yaml block and a `producer:` line, the cut returns the report whole. `rest` then starts at `"\nproducer: Darn-Write"`. Correct.
  - Empty reason, rendered as `"```\n\n```"`: `end` is 1 and the reason is `""`. Correct.
  - Two fence lines with nothing between, `"```\n```\n"`: `end` is 0, `min(1,0)` guards the slice and the reason is `""`. Correct.
  - A fence as the last line with no trailing newline: the `min(offset, len)` guard holds and it returns not-ok. Correct.
  - An unclosed fence returns not-ok and `Parse` falls back to the whole text, as before. Correct.
  - A pre-change note with a one-line reason holding inline backticks is not a fence-only line, so it parses as before. Correct.
- `haltnote.Parse`
  - Lines like `state:` or `producer:` inside the report no longer reach the field scan once it is cut. Correct.
  - A multi-line reason with `"\r\n"` round-trips with its `\r` kept. Correct.
- `haltnote.Render` puts `fenceFor(n.Reason)` at both ends, and no line of the reason can equal a fence longer than its longest run. Correct.
- `shedengine.stepLocked`, the Halt / no-OnStuck arm: `HaltReport = TrimSpace(output.Reason)`.
  - `" \t\r\n "` gives `""`, so the note falls back to `Reason`, which is `ReasonNoOnStuckTarget`.
  - `" line one\r\n\nline two\n"` gives `"line one\r\n\nline two"`.
  - `oneLine` trims with the same `strings.TrimSpace`, so a one-line reason gives `HaltReport == Reason` and the note text is unchanged.
  - Correct.
- `shedengine.Run`
  - It copies `res.HaltReport` on the final return. Correct.
  - The `restoreUnderRunLock` blocked return carries no report and falls back to the one-line reason. Correct.
- `shedengine` reroute-cap blocked arm (`reroute.go:71-75`, unchanged): the reason embeds `stuckReason(output.Reason)`, the producer's own reason on one line, and sets no `HaltReport`. See finding 1.
- `loomcli.blockedReason`: `("", "r")` gives `"r"` and `("a\nb", "a b")` gives `"a\nb"`. Correct.
- `loomcli.loomAfterStep` and `loomPostRun` blocked arms: `ClassifyHalt` now gets the report instead of the one-line reason.
  - Its only text check is `HasPrefix(reason, ReasonBounceBudgetExhausted)`.
  - The budget arm sets no `HaltReport`.
  - For a Halt Stuck, the trimmed report and the one-line reason share their first line, so the anomaly kind is unchanged.
  - Correct.
- `reportengine.failureClass` reading a multi-line `note.Reason`: `strings.Fields` folds the newlines the same way, so the class matches the one-line form. Correct.
- The step envelope (`shedverbs/step.go:137`) emits `res.Reason` by an explicit key, so `HaltReport` does not leak into JSON output. Correct.
- `loomcli.cwdResolver` and `armServing`, and the `resolvePersistentPreRun` pre-run:
  - `lint-comments` resolves with `ResolveWithin`.
  - `output-paths` and `validate-description` resolve with `ResolveInside`.
  - Every other verb resolves with `Resolve`.
  - From `root/nested/deeper`, `resolveTolerant(cwd, false)` skips the anchor check and builds from `ownerRoot`.
  - Outside a git repo, `ErrNotAGitRepo` is passed through bare as before.
  - Correct.
- `wiringArmWorktreeFileVerbs` subfolder case: `MkdirAll` and `RemoveAll` touch an empty directory that git does not track, and the assert pins `DescriptionPath` under the root. Correct.

**Findings**

1. LOW · design · `internal/shedengine/reroute.go:71-75` (unchanged; the gap sits beside the changed arm at `internal/shedengine/run.go:436`)
   - The reroute-cap blocked halt still quotes the producer's own reason on one line, because no `HaltReport` is set on that arm.
   - So an agent's multi-section report that ends a run through the reroute cap still reaches `loom-halt.md` flattened.
   - Evidence: `reroute.go:71` builds `reason` with `stuckReason(output.Reason)`, and the `StepResult` at `reroute.go:75` has no `HaltReport`.
   - This is a composed reason, not the report as a whole, so it is low.

No other wrong result, swallowed error or inconsistent failure-path state turned up in the changed code.

Tool calls:
1. Read `shedengine.oneLine` (`run.go:58-75`), the `shedverbs/step.go` envelope keys, and `looparm.go:310-330`. My context lacked `oneLine`'s trim set, whether `Result` or `StepResult` is marshalled into the envelope, and the interrupted note's multi-line reason source.

No throwaway repository was created.
