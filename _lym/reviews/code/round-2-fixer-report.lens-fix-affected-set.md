```yaml
lens: fix-affected-set
outcome: reported
```

Task: check whether the F1 fix covers every site where a catch-up can list a run as Detached.

**Unchecked findings:** none. F1 is the only finding.

**Catch-up call sites** (non-test `CatchUp(` callers):

| Site | What happens to `report.Detached` |
|---|---|
| `internal/dobbyengine/catchupwait.go:69` (owed catch-up) | reported at `:75` |
| `internal/dobbyengine/handover.go:79` (beam hand-over) | reported at `:84` |
| `internal/battencli/wire.go:951` (pass catch-up, consumed by `catchUpRun`) | reported by the fix |
| `internal/adoptcli/deps.go:103` (adopt's hub-wide catch-up) | discarded |

**Findings**

- **LOW:** the changed `internal/dobbyengine/doc.go` catch-up bullets and the F1 fix cover the dobby and the `lym batten run` pass, but one catch-up caller still drops a detached run silently.
  - `internal/adoptcli/deps.go:102-104` runs `dobbyengine.CatchUp` over `battencli.HubRunSlugs(prime)` as `_, err :=`, and `internal/adoptcli/foreground.go:145` sees only the error.
  - A hand-detached run met by that catch-up succeeds with no word of it. If it is owned elsewhere, its hand-over is also skipped.
  - The new bullet and the one above it name only the dobby and the pass as posting, so nothing says adopt stays silent.
  - This site is outside the path F1's `location` and `fix` name (`catchUpRun`). A running dobby does not owe a catch-up just because adopt ran one, as far as the code in context shows. I did not read adopt's flow past these lines.

No throwaway repositories created.

**Tool calls**
1. Grep for catch-up callers and `report.Detached` across non-test Go under `internal` and `cmd`: context held only the battencli and dobbyengine matches.
2. Read `internal/adoptcli/deps.go:85-120` and grepped `CatchUp` in `adoptcli`: context did not include that package.
