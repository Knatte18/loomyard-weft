# Card 5 — module-log

**Create:**
- `lymnet/netlog/netlog.go`
- `plan:lymnet/netlog#Sink` -> `type Sink struct`
- `plan:lymnet/netlog#Set` -> `func Set(sink Sink)`
- `plan:lymnet/netlog#Debug` -> `func Debug(msg string, args ...any)`
- `plan:lymnet/netlog#Info` -> `func Info(msg string, args ...any)`
- `plan:lymnet/netlog#Warn` -> `func Warn(msg string, args ...any)`
- `plan:lymnet/netlog#SetOutput` -> `func SetOutput(w io.Writer)`

**Edit:**
- `cmd/lym#main`
- `docs/overview.md`

**Uses:**
- `lymnet/spawn#SetLog`
- `internal/logger#SetOutput`

**Intent:** Give the module one owner of log lines, the counterpart of `internal/logger`, before the farm's code moves in.
That code logs at Debug, Info and Warn, and the server sends its process's later lines to a file in its RAM root.

- `Sink` holds four functions: `Debug`, `Info` and `Warn`, each `func(msg string, args ...any)`, and `SetOutput func(io.Writer)`.
  A nil function drops its lines, so a process that hands no sink in logs nowhere.
- `Set` stores the sink in an `atomic.Pointer`, as `spawn.SetLog` stores its function.
- `cmd/lym`'s `main` calls `netlog.Set` with `logger.Debug`, `logger.Info`, `logger.Warn` and `logger.SetOutput`, beside its `spawn.SetLog` call
  and ahead of the farm modes, so no farm line is lost.
- `spawn.SetLog` stays: process starts keep their own hand-in.
- The package doc comment states the two hand-ins' split, and `docs/overview.md`'s tree gains a line for `lymnet/netlog/`.

No test of its own is planned: the server's log file test, `TestServerLogsToItsRAMRoot`, drives the sink once the farm's code logs through it.

**ImpactSummary:** Additive; `main` hands four functions in, and nothing logs through the package until the farm's packages move.
