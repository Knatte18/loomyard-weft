# Card 3 — The broker's client speaks shuttle's Broker, and a brokered run records its strand

**Create:**
- `plan:internal/strandbroker#Client` -> `type Client struct`
- `plan:internal/strandbroker#NewClient` -> `func NewClient(creel *creelengine.Client, cap time.Duration) *Client`
- `plan:internal/strandbroker#Client.Start` -> `func (c *Client) Start(spec shuttleengine.Spec) (shuttleengine.BrokerTicket, error)`
- `plan:internal/strandbroker#Client.StartKind` -> `func (c *Client) StartKind(kind, target string, attempt int) (shuttleengine.BrokerTicket, error)`
- `plan:internal/strandbroker#Client.Relaunch` -> `func (c *Client) Relaunch(kind, target string) (shuttleengine.BrokerTicket, error)`
- `plan:internal/strandbroker#Client.End` -> `func (c *Client) End(strand string) error`
- `plan:internal/strandbroker#Client.List` -> `func (c *Client) List() (shuttleengine.BrokerListing, error)`
- `plan:internal/strandbroker#Client.call` -> `func (c *Client) call(verb string, request Request) (Answer, error)`
- `plan:internal/strandbroker#specOf` -> `func specOf(spec shuttleengine.Spec) Spec`
- `plan:internal/strandbroker#RunStrand` -> `type RunStrand struct`
- `plan:internal/strandbroker#WriteRunStrand` -> `func WriteRunStrand(dir string, strand RunStrand) error`
- `plan:internal/strandbroker#ReadRunStrand` -> `func ReadRunStrand(dir string) (RunStrand, bool, error)`
- `plan:internal/strandbroker#TestClient_SpeaksTheBrokerVerbs` -> `func TestClient_SpeaksTheBrokerVerbs(t *testing.T)`
- `plan:internal/creelcli#BrokerDial` -> `func BrokerDial(location *lymcwd.Location) func() (shuttleengine.Broker, error)`

**Edit:**
- `internal/strandbroker#BrokeredRun`
- `internal/strandbroker#Handler.brokeredRuns`
- `internal/loomcli#loomCLI.runBrokeredUngatedStart`

**Extends:**
- `internal/strandbroker/doc.go`
- `internal/creelcli/doc.go`
- `internal/loomcli/doc.go`

**Uses:**
- `internal/strandbroker#Request`
- `internal/strandbroker#Spec`
- `internal/strandbroker#Answer`
- `internal/strandbroker#RunResult`
- `internal/strandbroker#GatedKind`
- `internal/strandbroker#RelaunchKind`
- `internal/creelengine#Broker`
- `internal/creelengine#VerbBrokerStart`
- `internal/creelengine#VerbBrokerList`
- `internal/creelengine#VerbBrokerEnd`
- `internal/creelengine#VerbBrokerRelaunch`
- `internal/creelcli#hubGeometry`
- `internal/creelcli#clientSeam`
- `internal/shuttleengines#KeepWarm`

**After:**
- `1-creel-broker-call`
- `2-shuttle-brokered-runner`

**Intent:**
D3's client step and D5's join source: strandbroker owns the request and answer shapes (strand-broker-daemon), so it is the package that turns shuttle's `Broker` calls into them.

`Client` implements card 2's `shuttleengine.Broker` over a creel client and a cap.
Each method builds a strandbroker `Request` and sends it through `call`, which marshals it, calls card 1's `creelengine.Client.Broker` with the matching broker verb and the cap, and decodes the `Answer`.
- `Start` sends `broker-start` with `specOf(spec)` and the spec's prompt as the request's `Prompt` text, so the broker opens no file the caller names (D5).
  `specOf` copies every field strandbroker's `Spec` declares, the refused ones included, so a refused field reaches the broker and is refused there with its rule, never dropped here.
- `StartKind` sends `broker-start` with `Gated` set to the kind, `Target` and `Attempt`, and no spec or prompt.
- `Relaunch` sends `broker-relaunch` with `Relaunch` and `Target`; `End` sends `broker-end` with `Target`.
- `List` sends `broker-list` and maps the answer's strands and runs onto shuttle's `BrokerListing`:
  `Ended` is taken from the listing's `EndedNoResult` (a run whose runner is gone with no result recorded), never recomputed from `RunnerLive`;
  a recorded `RunResult` becomes the `BrokeredResult` (outcome, answer bytes, run directory, error with its way forward),
  and its `GateVerdict` string maps onto shuttle's `*GateOutcome`: `pass` to `Passed` true, `fail` to `Passed` false, empty to nil.

`RunStrand` is the strand an ungated brokered run started: its GUID, full name and shuttle run directory.
`WriteRunStrand` writes it as `strand.json` in the run's broker run directory through `internal/state`'s JSON writer, and `ReadRunStrand` reads it back through the tolerant reader, answering whether it exists; strandbroker stays the sole parser of its run directory's files.
`BrokeredRun` gains `Strand RunStrand`, which `Handler.brokeredRuns` fills from `ReadRunStrand` beside the request and result it reads per run, so `list` carries the strand of a run once it started.
`Handler.facts` reads its runs only through `brokeredRuns`, so it needs no edit of its own.
`loomCLI.runBrokeredUngatedStart` probes with `ProbeGated(spec, nil)` in place of `Attach` and, when no live run matches, starts with `StartGated(spec, nil)` in place of `Run`;
both hand back a `*Run`, so it writes the strand of the handle it holds with `WriteRunStrand` (GUID from `Run.StrandGUID`, full name from `Run.StrandName`, run directory from `Run.RunDir`) either way,
then waits the handle and records the result as it does now;
so a tented caller's `Start` and `Stop` find the strand of their own run without matching strands to runs by guesswork.
The record is written outside every tent, in the broker run directory D7 guards.

`creelcli.BrokerDial` lives in the new file `internal/creelcli/brokerdial.go`, since `internal/creelcli/cli.go` sits near `PATTERN-file-length`'s cap.
It answers the dial a tented verb hands the reed-access seam: it resolves the location's hub geometry through `hubGeometry`,
builds a creel client with an empty claim and a nil spawn, so the client never starts a daemon from a tent (`hubgeom.RefuseHubDaemonFromSession`), on the seam's clock,
and answers `strandbroker.NewClient` over it with the cap `shuttleengines.KeepWarm` resolves for the caller's strand name from `LYM_STRAND_NAME` over the location's config layers (`PATTERN-daemon-wakeups`).
The claim is empty since the broker places the caller from its peer and identity record alone and refuses a program claim.

What it lets through: nothing the broker does not already rule on; the client carries a caller's typed spec and prompt to the broker, which places and scopes it.

`TestClient_SpeaksTheBrokerVerbs` (tier0, about 0.3 s, in strandbroker's package) runs creel's daemon in process through `creelengine.Run` over a temp geometry, a fake delivery and a recording `creelengine.Broker` that hands back fixed answer bytes, and drives a `Client` over a creel client to it:
- `Start` of a spec with output files, a prompt and `NameOverride` set reaches the recorder as `broker-start` whose decoded `Request` holds the spec's fields, `NameOverride` included, and the prompt as text;
- `StartKind` reaches it as `broker-start` with the kind, target and attempt and no spec;
- `End` and `Relaunch` reach it with their target and kind;
- `List` over an answer holding a run with `EndedNoResult` set, and a run with a recorded `fail` gate verdict, result and strand, maps to one `Ended` run and one with its `BrokeredResult` (gate outcome `Passed` false) and strand GUID;
- `WriteRunStrand` then `ReadRunStrand` in a temp directory round-trips the strand, and `ReadRunStrand` of an empty directory answers not found.
The listing's mapping is what the join reads to judge a run finished or failed, so it carries its rows.

`doc.go` of strandbroker gains the client and the strand record; creelcli's gains `BrokerDial`; loomcli's names the strand record the runner writes.

**ImpactSummary:** strandbroker gains its client and one run-directory file, BrokeredRun one field that only list fills, and the runner's ungated start one write; creelcli gains one exported dial; no existing caller changes.
