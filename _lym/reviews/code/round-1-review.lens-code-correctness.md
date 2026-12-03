```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I traced each function and branch the diff adds or changes with concrete inputs, including zero, nil and failure cases.

**Functions and branches traced**
- `dobbyengine.recordListing(now, runs)`, first tick with `ListingPath` set: it writes `{PID, StartTicks, WrittenAt: now, Runs}`. Correct.
  - With the same runs on a later tick, the `reflect.DeepEqual` short-circuit writes nothing, so `WrittenAt` stays at the last change. That matches the doc. Correct.
  - With an empty `ListingPath` it returns at once. Correct.
  - When `state.WriteJSON` fails, `listingWritten` becomes false and the next tick rewrites with that tick's `now`. Correct.
- `drivePasses` passes the tick's `now` to `recordListing`. Correct.
- `Listing.WrittenAt` has `omitzero` and the module is on Go 1.26, so the tag is honoured. A record without the key decodes to the zero time. Correct.
- `DobbyViewReader.runs`:
  - Live dobby, reader not told to ignore, record found with matching PID and ticks: returns the drawn runs and `&amp;listing`. Correct.
  - Not live: falls back to the run files, nil listing. Correct.
  - Live, but `ignoreListing` is true: never reads the record and falls back to the files. Correct.
  - Record absent, or PID/ticks mismatch: falls back to the files. Correct.
  - `ReadListing` fails: returns `nil, nil, err`, and the error reaches `Read` as "list the runs: read the dobby's listing record". Correct.
  - `lockHeld` fails: returns the error. Correct.
- `DobbyViewReader.Read`:
  - `saved` is nil: `RunsFromBuilt`, zero time, a Debug line naming the run files. Correct.
  - `saved` is non-nil with `WrittenAt` set: `RunsFromSaved`, the write time, and age as `now.Sub` rounded. Correct.
  - `saved` is non-nil with zero `WrittenAt` (a record from an older binary): the view is right (`saved`, `runs_listed_at` omitted), but the Debug age is wrong. See the finding.
- `IgnoreSavedListing` sets the flag, and it holds for every later `Read`. Correct.
- `BuildView` copies `RunsFrom` and `RunsListedAt` as given. When neither is set, the view is unchanged (empty, zero, both omitted from JSON). Correct.
- `statusCmd`: the `--build-listing` flag binds to `buildListing`, which `RunE` reads when the command runs. Correct.
- `dobbyStatus(…, buildListing)` passes it to every worktree's `readDobbyView`. Correct.
- `readDobbyView` with `buildListing` false is identical to the moved code. With it true, it calls `IgnoreSavedListing` before `Read`. A `NewDobbyViewReader` error is returned as before. Correct.
- `-vv` reaches Debug: `logger.SetVerbosity(2)` sets the Debug level on stderr (`internal/logger/logger.go:330`). Correct.

**Findings**

1. **LOW, design** — `internal/battencli/dobbyreads.go:56-57` (diff piece 003, `Read`)
   - **Summary:** a drawn record with no `written_at` logs `written_at=0001-01-01` and a nonsense age.
   - **How it happens:** `now.Sub(time.Time{})` saturates at the maximum duration, about 2562047h. So `-vv` reports a record roughly 292 years old instead of saying the record carries no stamp.
   - **When it happens:** a dobby still running an older binary after an upgrade writes records without the stamp. It rewrites only when its listing changes, so the window can be long. The summary's design decision admits such records as current.
   - **Evidence:**
     - The Debug call `"age", now.Sub(listedAt).Round(time.Second)`, with `listedAt = saved.WrittenAt` (diff 003 lines 55-57).
     - The `WrittenAt` doc: "zero in a record that carries no stamp" (diff 005 line 36).
   - **Fix:** when `WrittenAt` is zero, log that the record carries no write time and omit `written_at` and `age`.

Throwaway repositories created: none.

Tool calls:
1. Read the `go.mod` Go version, the tail of `recordListing` and `configureFromEnv`: I needed whether `omitzero` is honoured and the `recordListing` success branch, which the diff hunk cut off.
2. Grepped for the `SetVerbosity`/`-vv` wiring: I needed to confirm `-vv` reaches the Debug level, and the manifest held only the logger's header lines.
