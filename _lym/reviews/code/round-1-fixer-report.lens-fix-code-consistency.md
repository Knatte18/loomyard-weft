```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set (fix-code-consistency).

**Findings whose set I left unchecked:** none. I searched the sets for F1, F2, F4 and F9; the other findings have a single site.

**LOW: docs still call the settle records the Go driver's alone**
- Changed text: `internal/sheddriver/settle.go`, header ("one JSON line per action a driver takes at a stop"), and `recordParkHandBack` in `internal/loomcli/commitrecords.go`.
- `lym loom commit-records --park`, the LLM driver's park, now appends to the file too.
- These twins still say "Go driver's":
  - `internal/shedrun/settle.go:1` ("the Go driver's settle-record format")
  - `internal/shedrun/paths.go:49` ("filename of the Go driver's settle records")
  - `internal/shedrun/paths.go:540` ("path to the Go driver's settle records")
  - `internal/shedrun/paths.go:583` ("the Go driver's settle-records file")

**LOW: descriptions of the park leave out the new record**
- Changed behaviour: `--park` now records a hand-back. Only the command's Long text says so.
- `internal/loomcli/commitrecords.go`: the file header still says the verb "commits the run's records at driver stop and starts the pair's pusher".
- The same file: the `--park` flag help still reads "after committing, write the driver park marker holding this stop report path", though the record is written before the commit.
- `internal/loomcli/doc.go:363-365` describes the park marker and `commit-records` with no word of the hand-back a park records.

I found no issue in `internal/battencli/dobbynotice.go`, the other place that lists arbiter attempts. `orphanedAttempt` in `internal/dobbyengine/stopstall.go` only acts on an unsettled attempt, so the change does not reach it. I created no throwaway repository.

Tool calls:
1. grep for settle-record references in docs and comments: my context held only the `sheddriver` ones.
2. grep for attempt listers and "open attempt" wording: needed for the F4 and F9 sets.
3. grep for `commit-records` and park marker sites: needed for the F2 set.
4. read `internal/battencli/dobbynotice.go` and `internal/loomcli/doc.go` spans: neither was in context.
5. grep of `docs/overview.md`, `shedarbiter` and `arbiterstop` docs for attempt and hand-back wording: not in context; nothing to report.
6. grep of `internal/dobbyengine` for how attempts are matched: not in context.
