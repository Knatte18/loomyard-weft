```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced each function and branch the diff adds or changes, step by step.

**Cases run**

- `Render`, unfolded row with `Repeats: 0` and `LastAt: ""`: writes no fold field, so the bytes match the base. Correct.
- `Render`, folded and routed row, as in the haltnote fixture: writes `… / repeats 2, last at <t> / routed to X`. Correct.
- `Render` with `Repeats: 2` and `LastAt: ""`: writes `repeats 2, last at ` with a trailing space, and `Parse` reads it back as Repeats 2 and LastAt "". The round trip holds. `appendOrFold` cannot produce this row, because it always sets `LastAt = entry.At` (`internal/shedengine/run.go:765`). Correct.
- `Render` with `Repeats: -1` or `Repeats: 0` and a non-empty `LastAt`: writes no fold field. Neither row can be produced, since `Repeats` only goes up from 0 (`run.go:764`). Correct.
- `parseRow` on a note from an older binary, `- P / stuck / t / routed to X`: RoutedTo is X, as on the base. Correct.
- `parseRow` on a three-field row `- P / done / t`: `parts[3:]` is empty, so the row has the base value. Correct.
- `parseRow` on fewer than three fields `- P / done`: returns `false`. Unchanged and correct.
- `parseRow` on the fields in reverse order, `- P / stuck / t / routed to X / repeats 2, last at u`: both fields are read. Correct.
- `parseRow` on an unknown field, `- P / stuck / t / foo`: the field is skipped, which matches `Parse`'s documented tolerance (`internal/haltnote/haltnote.go:96`). The base kept a fourth field without the prefix whole in RoutedTo. No writer ever emitted such a field, so nothing real changes. Correct.
- `parseRow` on a malformed fold, `repeats x, last at u`: `Atoi` fails, giving Repeats 0 and LastAt `u`. The error is dropped silently, as the tolerant-parse contract allows. Rendering that parsed row again drops the field. The row is only read, never rewritten from disk. Acceptable.
- `parseRow` on `repeats 2` with no infix: `Cut` reports not found and gives count `2`, so Repeats is 2 and LastAt "". Correct.
- `parseRow` on a route that holds the separator, `routed to A / B`: the base gave RoutedTo `A / B`, but the change gives `A` and drops `B`. A route is a recipe row name, and row names never hold ` / `. The base already broke on a producer holding ` / `. See the NIT below.
- `writeHaltNote` row literal (`internal/loomcli/halt.go:80`): copies `Repeats` and `LastAt` from the matching `shedengine.HistoryEntry` fields (`internal/shedengine/status.go:105-108`). Both types are `int` and `string`. Correct.
- The diff adds no error paths. `writeHaltNote`'s write error is still wrapped and returned as before.

**Findings**

1. NIT, design, `internal/haltnote/haltnote.go:158-166`: a route value holding ` / ` is now cut short. The base's `SplitN(…, 4)` kept it whole, while `Split` gives RoutedTo `A` and silently drops `B`. Row names never hold the separator, so no real note is affected. A fix would bound the split, or take everything after `routed to ` as the route when it is the last field.

Outside my lens: the comment on `routedPrefix` (`internal/haltnote/haltnote.go:21`) still says the route opens "a history row's fourth field". The route is now the fifth field on a folded row. The haltnote test fixture folds a `reroute` row (`internal/haltnote/haltnote_test.go:70-71`), but `foldsInto` folds only Stucks (`run.go:810`).

I made no tool calls and created no throwaway repository.
