# Card 4 — raddle-context-work

**Create:**
- `plan:internal/loomcli#filedPartPackages` -> `func filedPartPackages(boardDir string, store boardengine.RaddleStore, sketch string, tasks []boardengine.Task) (map[string][]string, error)`
- `plan:internal/loomcli#inFlightRuns` -> `func inFlightRuns(location *lymcwd.Location, tasks []boardengine.Task, sketch string) []raddleparser.InFlightRun`

**Edit:**
- `internal/loomcli#raddleBoardContext`
- `internal/loomcli#TestRaddleBoardContext`

**Uses:**
- `internal/loomcli#readPeerLine`
- `internal/loomcli#runStatusTasks`
- `internal/boardengine#RaddleProposalRel`
- `internal/hubforge#AddPair`
- `internal/gitkit#CommitFile`
- `internal/loomcli/doc.go`

**Intent:**
Fill the two fields card 3 added from what lym holds, so `depends-missing` sees other splits' filed parts and the runs in flight.

`filedPartPackages` maps the slug of each open task, kind `task`, that the raddle store holds as filed by a Sketch other than `sketch` to its part's package paths.
It reads that Sketch's approved proposal at `filepath.Join(boardDir, filepath.FromSlash(boardengine.RaddleProposalRel(<sketch>)))` and parses it with `raddleparser.Parse`, once per Sketch.
A draft task and a released task are both open, so both are covered; a task no raddle run filed has no packages and is not checked.
A proposal file that is absent, or that no longer parses, gives its parts no packages: a store written under an older format must not stop a new split.
Any other read error is returned.
The store's project slug is no part of a proposal, so it gets no packages.

`inFlightRuns` returns, in board order, one `InFlightRun` per task of `runStatusTasks(tasks)` other than `sketch`.
Its paths come from `readPeerLine(location, slug).ChangedPaths`, the paths `lym loom peers` prints.
A peer whose paths could not be read, or that changed none, is left out.

`raddleBoardContext` sets each entry's `Packages` from `filedPartPackages`.
When `filing` is false it sets `InFlight` from `inFlightRuns`.
When filing it leaves `InFlight` unset and skips the git reads, since card 3's check does not run then.
The file header of `raddlecontext.go` and the function's comment say both.

`TestRaddleBoardContext` (tier1) widens:
- It writes `raddle/old-sketch/proposal.yaml`, a proposal whose part `old-part` lists the package `internal/x`.
  The board gains `old-part` as an open task.
- `hubforge.AddPair` adds a pair `peer`, whose board entry holds the run status `running · Plan-Write`.
  `gitkit.CommitFile` commits `internal/p/x.go` in it.
- A second call with `filing` false wants `old-part`'s `Packages` to be `[internal/x]` and `InFlight` to be exactly `{peer, [internal/p/x.go]}`.
  The existing filing call wants `InFlight` empty.
- The existing openness map gains `old-part` and `peer` as open, and its `Store` assertion stays `[old-sketch old-part]`.
The pair and the commit add about two seconds to the tier1 run; no tier0 test changes.

`loomcli/doc.go` does not describe the raddle context, so it stays as it is.

**ImpactSummary:** the board context of every raddle check outside filing now carries other splits' part packages and the in-flight runs' changed paths, at one git diff per running peer; the filing context gains only the packages.
