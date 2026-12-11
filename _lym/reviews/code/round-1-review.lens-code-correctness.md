```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete case through it and checked the result.

**List (function or branch: the case I ran, and the verdict)**
- `frictionReflectStep`, nil Shuttle or empty `HubFrictionRunsDir`: returns nil. Correct.
- `frictionReflectStep`, lock held by another dobby: `acquired=false`, err nil, the tick is skipped. Correct.
- `frictionReflectStep`, `reflectUnderLock` errors and the release also errors: the first error is kept. Correct.
- `frictionReflectStep`, pending is non-nil: the agent starts after the release. Correct.
- `reflectUnderLock`, record that does not decode (malformed JSON): `state.ReadJSON` wraps `ErrDecode` and the step fails on every tick. Nothing clears the record, so reflection on the machine stops until someone deletes the file by hand. `readKeptAgents` treats `ErrDecode` as absent; this path does not. Finding 3.
- `reflectUnderLock`, empty `Starter`, a foreign `Starter` and its own `Starter`: dispatch and `keptReflection` updates are correct.
- `clearForeignReflection`, starter worktree present with deadline +23h: leaves the record. Correct.
- `clearForeignReflection`, starter `.git` gone: clears the record and keeps every note. Correct.
- `clearForeignReflection`, deadline +24h+1m: clears. Correct.
- `settleReflection`, report present: goes to the report settle. Correct.
- `settleReflection`, no report and empty strand: the raw deadline applies. Correct.
- `settleReflection`, no report with a strand: the usage wait extends the deadline. Correct.
- `settleReflection`, before the deadline: sets `busy`. Correct.
- `settleReflection`, past the deadline: goes to `failReflection`. Correct.
- `settleReflectionReport`, delete fails partway: the notes already gone read as `ErrNotExist` and the record stays, so the next tick finishes the settle. Idempotent and correct.
- `settleReflectionReport`, a late note survives and a run directory holding only a temp name goes. Correct.
- `failReflection`, `Config()` errors: the step returns before it stops the strand or clears the record. A config that does not load blocks the deadline settle, though D4 says the starter settles whatever the model setting reads. Finding 4.
- `failReflection`, `clearReflection` succeeds and the retry `UpdateJSON` fails: the record is cleared and no failure is counted. The next tick starts a new attempt with no backoff. Finding 5.
- `failReflection`, `TimeoutMin=0`: see finding 1.
- `reflectionBackoff`: (30m,1)=30m, (30m,2)=60m and (30m,20)=24h are correct, with no overflow. (0,n)=0 leads into finding 1.
- `prepareReflection`, empty model or `ReflectEvery&lt;1`: returns nil. Correct.
- `prepareReflection`, `NextStart` in the future: returns nil. Correct.
- `prepareReflection`, slug dedup on sorted scan output: correct.
- `prepareReflection`, slug count below the threshold: returns nil. Correct.
- `prepareReflection`, `Resolve`, `EngineName` or `NearestOrch` errors: the error is returned and nothing is written. Correct.
- `prepareReflection`, `CopyNotes` fails: a partial attempt directory stays and no record is written. A later report settle removes it. Correct.
- `prepareReflection`, record write fails: no agent starts. Correct.
- `prepareReflection`, `TimeoutMin=0`: wrong. Finding 1.
- `startReflectionAgent`, `Start` errors: the record is left with no strand, which its deadline settles. Correct, though finding 2 applies.
- `startReflectionAgent`, record missing or naming another attempt: `errReflectionReplaced` is returned and the strand is stopped. Correct.
- `startReflectionAgent`, success: sets `keptReflection` and `busy`. Correct.
- `removeNotelessRunDirs`: an empty directory goes, a directory holding only `.copying` files goes, and a directory with a subdirectory, `.keep` or a note stays. An absent runs directory returns nil. Correct.
- `removeAttemptsBut`: keeps the current attempt, removes the rest, and an absent directory returns nil. Correct.
- `worktreeGone` and `worktreeRootGone` refactor: behaviour unchanged. Correct.
- `exitWorktreeGone`, `keptReflection` set: stops through `PrimeTidyShuttle`. Correct.
- `ScanRuns`: absent directory gives nil; stray files and temp names are skipped; output sorted by slug, then name. Correct.
- `renderNoteList`: empty input gives ""; one heading per slug in first-note order. Correct.
- `ReflectionPrompt` and `ReflectionSpec`: fields map as the test pins them. Correct.
- `LoadConfig`, `reflect_every=0`: refused. Default 5. Correct.
- beamcli `Config` seam: maps `Model`, `TimeoutMin` and `ReflectEvery`. Correct.

**Findings**

1. MEDIUM, design. `internal/dobbyengine/reflect.go`, `prepareReflection` and `failReflection`.
   `loom.friction.timeout_min=0` is a valid setting meaning "defer to `shuttle.run_timeout_min`" (`internal/loomengine/config.go:903,913`). The step uses it raw. The record deadline becomes `now`, while the spec's `Timeout: 0` defers to shuttle's default. On the next tick there is no report and the deadline has passed, so `failReflection` stops the agent at once and counts a failure. `reflectionBackoff(0, n)` then returns 0, so the following tick starts a new agent. The result is a start-and-kill loop on every other tick that never files and never backs off.
   Evidence: `reflect.go` `timeout := time.Duration(cfg.TimeoutMin) * time.Minute` with `Deadline: now.Add(timeout)`, and `reflectionBackoff` with `wait := timeout`.
   Fix: resolve 0 to the shuttle run timeout for both the deadline and the backoff, or refuse 0 for the reflection.

2. LOW, design. `internal/dobbyengine/reflect.go`, `startReflectionAgent`.
   When `Start` fails, the record has no strand and sits until its deadline. For `timeout_min` minutes the starter reports nothing in flight, and only then counts the failure. That is acceptable and matches the summary's design decision, but no dobby log line names the failed start; only the episode warning does. Not a defect; listed as checked.

3. LOW, design. `internal/dobbyengine/reflect.go`, `readReflection` and `reflectUnderLock`.
   A malformed `reflection.json` or `retry.json` returns `state.ErrDecode` on every tick. Nothing clears it, so the hub's reflection on that machine halts for good. It is logged once per episode. `readKeptAgents` in `loop.go` treats `ErrDecode` as absent with a Warn, and this record could follow the same course.

4. LOW, design. `internal/dobbyengine/reflect.go`, `failReflection`.
   `Config()` is read before the strand is stopped and the record cleared. A dobby worktree whose loom config fails to load, for example any invalid loom key, never settles its timed-out reflection; the agent runs on until its own shuttle timeout. D4 says the starter settles whatever the model setting reads. Fix: stop and clear first, and read the config only for the backoff wait, or fall back to a default wait.

5. LOW, design. `internal/dobbyengine/reflect.go`, `failReflection`.
   The record is cleared before the failed attempt is counted. If the retry `UpdateJSON` fails, the attempt is uncounted and `NextStart` is unchanged, so the next tick starts again with no backoff. Fix: write the retry state before clearing the record.

Tool calls:
1. grep of `internal/loomengine/config.go` for `Friction.TimeoutMin` validation and `state.ErrDecode`: my context lacked whether 0 is a valid `timeout_min`.
2. sed of `config.go` lines 900–925: needed the meaning of zero ("defer to `shuttle.run_timeout_min`"), which the first grep did not show.

I created no throwaway repositories.
