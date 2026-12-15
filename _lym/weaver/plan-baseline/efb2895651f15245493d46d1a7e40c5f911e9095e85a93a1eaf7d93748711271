# Card 9 — pattern-hub-view

**Edit:**
- `PATTERN.md`

**Create:**
- `pattern/PATTERN-hub-view.md`
- `cmd/lym/browserserver_test.go`

**After:**
- `4-board-writes`
- `6-retire-board-server`

**Intent:** Add the entry `PATTERN-hub-view` with its background and its scan, now that one server is left.

`PATTERN.md` takes this line in `## CLI and config`, right after `PATTERN-cli-cobra`:

```markdown
- `PATTERN-hub-view` — Serving a browser page: only `lym view`'s one machine-wide loopback server, cookie token, own-origin CSP; its actions run lym verbs as children from its action table, board writes in process. (test) — [background](pattern/PATTERN-hub-view.md)
```

Its 270 bytes would pass the headroom line, so the record shortens two entries, whose lines become:

```markdown
- `PATTERN-test-stand-ins` — A stand-in: never for a repository module's state, records, config or output; drive that module or move the test there. Outside: below the one module reaching it, one per boundary, only recordings, held by a contract test. — [background](pattern/PATTERN-test-stand-ins.md)
- `PATTERN-test-isolation` — Testing package: hermetic git and `tmuxkit.Main`; shared support in one `internal/testkit/<kit>/`; a read-only or unreadable directory via `permkit.Chmod`; hub fixtures via `hubforge`; a farm server started only through `lymbin`. (test) — [background](pattern/PATTERN-test-isolation.md)
```

Both background files already hold what the lines drop: that a rebuilt recording stays marked and no note asks for one,
and the names `lymbin.StartFarm` and `lymbin.StartUnprivilegedFarm`.
The overview lands at 15561 bytes, under the line of 15564.

`pattern/PATTERN-hub-view.md` follows the shape of the other background files.
It states the rule and then each clause with what holds it:

- One server: no package but `internal/hubview` starts an HTTP server; the scan holds it.
- Loopback, cookie token, Host and Origin checks, and a policy that admits the server's own origin alone: `hubview`'s `TestServer`.
- An action runs a lym verb as a child from `actionTable`, with checked arguments and no session variable: `hubview`'s action tests.
- Board writes run in process through `Board.Expecting` and the board's exported methods, under the server's action hold: `TestBoardWrites`.
- A setting written through the hub's own function, as the autonomy switch does, is the one other write; review holds that no more are added.
- Bound: the scan sees the named constructors of `net/http` only, so a server built another way is review's to find.

`browserserver_test.go` is `tier0`, marked `//lym:guard` like its neighbours.
`TestBrowserServer_OnlyTheHubViewStartsOne` walks the production Go files under `internal`, `cmd` and `tools` through `scankit.Walk`.
In a file that imports `net/http`, under any name, it reports each use of `Server`, `Serve`, `ServeTLS`, `ListenAndServe` and `ListenAndServeTLS` of that import.
A use outside `internal/hubview` fails and names the file, the line and the entry.
A use inside it must exist, so a scan that stops seeing servers fails too.
A detector subtest gives planted sources: a server literal, a call under an import alias, a client call, and a method named `Serve` on another type.
The walk shares the scans' parsed files and adds about 0.3 seconds to a `tier0` run.

**ImpactSummary:** One new guard test and entry; two entries shorten without changing their rules.
