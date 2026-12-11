# Card 2 — Shuttle's runner runs, joins and stops through a broker inside a tent

**Create:**
- `plan:internal/shuttleengine#Broker` -> `type Broker interface`
- `plan:internal/shuttleengine#BrokerTicket` -> `type BrokerTicket struct`
- `plan:internal/shuttleengine#BrokerListing` -> `type BrokerListing struct`
- `plan:internal/shuttleengine#BrokeredStrand` -> `type BrokeredStrand struct`
- `plan:internal/shuttleengine#BrokeredRun` -> `type BrokeredRun struct`
- `plan:internal/shuttleengine#BrokeredResult` -> `type BrokeredResult struct`
- `plan:internal/shuttleengine#ErrNoBrokerRequest` -> `var ErrNoBrokerRequest error`
- `plan:internal/shuttleengine#ErrJoinCapPassed` -> `var ErrJoinCapPassed error`
- `plan:internal/shuttleengine#NoBrokerRequest` -> `func NoBrokerRequest(what string) error`
- `plan:internal/shuttleengine#NewBrokeredRunner` -> `func NewBrokeredRunner(broker Broker, engines EngineSet, anchorPath, worktreeRoot string, cfg Config, joinCap time.Duration) *Runner`
- `plan:internal/shuttleengine#Runner.Brokered` -> `func (r *Runner) Brokered() bool`
- `plan:internal/shuttleengine#Runner.RunKind` -> `func (r *Runner) RunKind(kind, target string, attempt int) (BrokeredResult, error)`
- `plan:internal/shuttleengine#Runner.Relaunch` -> `func (r *Runner) Relaunch(kind, target string) (BrokeredResult, error)`
- `plan:internal/shuttleengine#Runner.JoinRun` -> `func (r *Runner) JoinRun(id string) (BrokeredResult, error)`
- `plan:internal/shuttleengine#Runner.startBrokered` -> `func (r *Runner) startBrokered(spec Spec, gate GateSpec) (*Run, error)`
- `plan:internal/shuttleengine#Runner.attachBrokered` -> `func (r *Runner) attachBrokered(spec Spec) (*Run, bool, error)`
- `plan:internal/shuttleengine#Runner.runningMatch` -> `func (r *Runner) runningMatch(spec Spec) (BrokeredRun, bool, error)`
- `plan:internal/shuttleengine#Runner.join` -> `func (r *Runner) join(id string, until func(BrokeredRun) bool) (BrokeredRun, error)`
- `plan:internal/shuttleengine#Run.waitBrokered` -> `func (run *Run) waitBrokered() (Result, error)`
- `plan:internal/shuttleengine#brokeredHandle` -> `type brokeredHandle struct`
- `plan:internal/shuttleengine#resultOfBrokered` -> `func resultOfBrokered(run BrokeredRun) (Result, error)`
- `plan:internal/shuttleengine#BrokerReed` -> `type BrokerReed struct`
- `plan:internal/shuttleengine#NewBrokerReed` -> `func NewBrokerReed(broker Broker) *BrokerReed`
- `plan:internal/shuttleengine#BrokerReed.Status` -> `func (b *BrokerReed) Status() (reedengine.StatusResult, error)`
- `plan:internal/shuttleengine#BrokerReed.ResolveStrandGUID` -> `func (b *BrokerReed) ResolveStrandGUID(name string) (string, error)`
- `plan:internal/shuttleengine#BrokerReed.AddStrand` -> `func (b *BrokerReed) AddStrand(spec reedengine.AddSpec) (reedengine.Strand, error)`
- `plan:internal/shuttleengine#BrokerReed.RemoveStrand` -> `func (b *BrokerReed) RemoveStrand(guid string, recursive bool) (reedengine.Removed, error)`
- `plan:internal/shuttleengine#BrokerReed.EndStrandProcess` -> `func (b *BrokerReed) EndStrandProcess(guid string) error`
- `plan:internal/shuttleengine#BrokerReed.ReleaseStrandHold` -> `func (b *BrokerReed) ReleaseStrandHold(guid string) error`
- `plan:internal/shuttleengine#BrokerReed.RelaunchStrand` -> `func (b *BrokerReed) RelaunchStrand(guid string, spec reedengine.RelaunchSpec) error`
- `plan:internal/shuttleengine#BrokerReed.SendText` -> `func (b *BrokerReed) SendText(guid, text string, submit bool) error`
- `plan:internal/shuttleengine#BrokerReed.SendKey` -> `func (b *BrokerReed) SendKey(guid, key string) error`
- `plan:internal/shuttleengine#BrokerReed.CapturePane` -> `func (b *BrokerReed) CapturePane(guid string) (string, error)`
- `plan:internal/shuttleengine#BrokerReed.CapturePaneStyled` -> `func (b *BrokerReed) CapturePaneStyled(guid string) (string, error)`
- `plan:internal/shuttleengine#BrokerReed.PasteSubmit` -> `func (b *BrokerReed) PasteSubmit(guid, text string, submit bool) error`
- `plan:internal/shuttleengine#BrokerReed.OperatorActive` -> `func (b *BrokerReed) OperatorActive(guid string) (bool, time.Duration, error)`
- `plan:internal/shuttleengine#BrokerReed.SetWaitMark` -> `func (b *BrokerReed) SetWaitMark(guid, label string, start time.Time) error`
- `plan:internal/shuttleengine#fakeBroker` -> `type fakeBroker struct`
- `plan:internal/shuttleengine#TestRunner_Brokered` -> `func TestRunner_Brokered(t *testing.T)`

**Edit:**
- `internal/shuttleengine#Runner`
- `internal/shuttleengine#Run`
- `internal/shuttleengine#Runner.start`
- `internal/shuttleengine#Runner.attach`
- `internal/shuttleengine#Runner.Open`
- `internal/shuttleengine#Runner.StopStrand`
- `internal/shuttleengine#Run.Wait`
- `internal/shuttleengine#Run.Stop`
- `internal/shuttleengine#Runner.Inject`
- `internal/shuttleengine#Runner.AcceptStartupGate`
- `internal/shuttleengine#Run.queueShellNudge`
- `internal/shuttleengine#shellNudgeText`
- `internal/shuttleengine#Run.sendShellNudge`
- `internal/shuttleengine#completionSignalScannedFiles`
- `internal/shuttleengine#auditedNegativeVerdictReturns`
- `internal/shuttleengine/doc.go`
- `cmd/lym#fileLengthRatchet`

**Uses:**
- `internal/shuttleengine#ReedOps`
- `internal/shuttleengine#Spec`
- `internal/shuttleengine#OpenSpec`
- `internal/shuttleengine#Result`
- `internal/shuttleengine#GateOutcome`
- `internal/shuttleengine#normalizeAttachSpec`
- `internal/shuttleengine#outputFilesSetEqual`
- `internal/shuttleengine#pollFloor`
- `internal/shuttleengine#Runner.StartSession`
- `internal/shuttleengine#Run.StrandGUID`
- `internal/shuttleengine#awaitClock`

**Intent:**
D5's and D6's join, and the half of D6 that lives in shuttle: inside a tent a runner reaches no reed socket, starts and joins runs through a broker, and refuses what no broker request covers, naming the host shell.
The commit carries a `Pattern-Departure:` trailer citing `PATTERN-shuttle-provider-seam`'s "a negative finish after `allOutputFilesExist`", per the overview's Shared Decision on the join's verdict.

`Broker` is shuttle's view of the strand broker, in shuttle's vocabulary, so shuttle imports neither creel nor strandbroker, which fills it:
`Start(spec Spec) (BrokerTicket, error)` for an ungated start with `spec.Prompt` as text;
`StartKind(kind, target string, attempt int) (BrokerTicket, error)` for a named gated start;
`Relaunch(kind, target string) (BrokerTicket, error)`;
`End(strand string) error`, by the strand's full name;
`List() (BrokerListing, error)`.
`BrokerTicket` holds the run id and the run directory root the broker answers at once.
`BrokerListing` holds `BrokeredStrand`s (full name, GUID, starter, run directory, liveness) and `BrokeredRun`s (id, kind, output files, the GUID and name of the strand the host runner started for an ungated run once its startup passed, `Ended` for a run whose runner is gone with no result, and `Result *BrokeredResult`).
`BrokeredResult` holds the outcome, the gate verdict as a `*GateOutcome` (nil when the run had no gate), the kind's answer as raw JSON, the shuttle run directory, and an error text with its way forward.
A run is running while the listing holds no result for it and does not answer it `Ended`.

`NewBrokeredRunner` builds a runner over `NewBrokerReed(broker)` as its reed, with the broker and the join cap kept on new `Runner` fields; zero values of both, which every existing constructor leaves, mean today's in-process runner.
`Brokered` reports whether a broker is set.
`NoBrokerRequest(what)` returns an error wrapping `ErrNoBrokerRequest` that names `what` and the way forward: run the verb from a host shell, outside the tent.

`BrokerReed` is the `ReedOps` a brokered runner and its verb's direct reed reads hold:
`Status` answers the listing's strands as `StrandStatus` (GUID, name, liveness) and `ResolveStrandGUID` finds a strand by full name in the listing, so `await-forks`'s one reed call is answered by `list`;
every other method returns `NoBrokerRequest` naming its op, since no request types into, captures, adds, holds or relaunches a pane.
So `Send`, `Interrupt`, `Inject` and every other path of a brokered runner that drives a pane refuses through the reed it holds, with no branch of its own.

The branches, all of which the zero broker skips:
- `start` (behind `Start`, `StartGated`, `Run`, `RunGated` and `StartSession`) hands a brokered runner's call to `startBrokered`.
  A non-empty `GateSpec` is refused through `NoBrokerRequest`, naming the gated start and the four gated kinds as the brokered alternative, since a gate is a Go value no request carries:
  this is the refusal of seat's, weaver's and the dobby's agents' gated starts inside a tent, input any `StartGated` with gate entries on a brokered runner.
  Otherwise it normalizes the spec through `normalizeAttachSpec`, so its output files are absolute against the worktree root, and asks `runningMatch`:
  for a spec with at least one output file, the running runs (no result, not `Ended`) whose output-file set equals the normalized spec's (`outputFilesSetEqual`);
  one match is joined, more than one is refused naming every run id, as today's attach refuses several live matches, and a spec with no output file matches nothing.
  A run with a recorded result, or one answered `Ended`, is never joined, so a later start with the same files starts a fresh run, as today's attach treats a terminal record as respawn-eligible and D5 names starting again as an ended run's way forward.
  With no match it sends `Start` with the normalized spec, so the broker lists the run's output files as absolute paths and a later match compares like with like.
  Either way it then joins until the run's strand is listed or its result is recorded, filling the handle's run state with the strand's GUID, name and run directory, so `StartSession`, `Run.StrandGUID` and the callers that persist a guid read what they read today.
  The returned `*Run` carries a `brokeredHandle` (the broker run id) in a new `Run` field.
- `attach` (behind `Attach`, `AttachGated`, `ProbeGated`, `AttachIfLive` and `AttachIfLiveGated`) hands a brokered runner's call to `attachBrokered`, which asks `runningMatch` and answers the matched run's handle, or not found.
  It removes nothing: the host runner runs shuttle's attach probe, superseded-strand removal included, before it starts (D5).
- `Run.Wait` hands a brokered handle to `waitBrokered`, which joins the run by its id until its result is recorded and maps it through `resultOfBrokered`.
- `Run.Stop` and `StopStrand` of a brokered runner send `End` with the strand's full name from the listing.
  The listing holds only the caller's scope, so a GUID it lacks sends no `End` and fails naming the GUID as outside the caller's scope or gone, with the way forward of a host shell for a strand outside it.
- `Open` of a brokered runner sends an ungated `Start` of the session's role, model choice, segment, permission mode and skills with `Unawaited` set and no prompt, joins until its strand is listed, and answers its GUID, name and run directory.
`RunKind` sends `StartKind` and joins by the answered id until the result is recorded, answering it; `Relaunch` does the same through `Relaunch`.
`JoinRun` joins the run of id, any kind, until its result is recorded, answering it; it is the join by id that D5 names for a later call after the cap, and `lym shuttle join` (card 5) exposes it.
`RunKind`, `Relaunch` and `JoinRun` refuse on a runner with no broker, naming the in-process path, as a fail-loud wiring guard: every production caller checks `Brokered` or the tent mark first.

`join` polls `List` once a `pollFloor` on the runner's clock (`PATTERN-daemon-wakeups`).
It answers the run once `until` holds; a run is finished only on its recorded result, whatever its output files show.
A run the listing answers as `Ended` fails naming the run id, with the way forward of starting it again.
A run absent from the listing fails naming the run id, that it lies outside the caller's scope or its broker run record is gone, and the way forward of starting it again from the caller that owns it.
When the join cap passes it returns an error wrapping `ErrJoinCapPassed` that names the run id and the way forward `lym shuttle join <id>`, which joins the run by its id whether it is still running or has since recorded its result.
`resultOfBrokered` maps outcome, gate, run directory and strand GUID onto `Result`, and a recorded error onto a returned error naming the run.

What it lets through: a tented runner reaches the broker's four requests and nothing else; bound by the broker's own placement and scope rules (strand-broker-daemon).

The join's negative exits are completion-signal returns: `internal/shuttleengine/brokered.go` joins `completionSignalScannedFiles`, and each negative-verdict return the card adds in `brokered.go`, `wait.go`, `stop.go` and `attach.go` joins `auditedNegativeVerdictReturns` with its justification:
the brokered caller's verdict is the host runner's recorded result, which shuttle's own loop reached after `allOutputFilesExist` on the host, and an `Ended`, absent or capped run is a mechanism failure, never a judgment of the run's outputs.

`run.go` and `wait.go` are in `cmd/lym/filelength_test.go`'s ratchet, so they may only shrink.
New code goes in the new file `internal/shuttleengine/brokered.go`; each branch in a ratcheted file is a call of at most two lines.
`Runner.Inject` and `Runner.AcceptStartupGate` move unchanged from `run.go` to the new file `internal/shuttleengine/paneinputs.go`,
and `Run.queueShellNudge`, `shellNudgeText` and `Run.sendShellNudge` move unchanged from `wait.go` to the new file `internal/shuttleengine/shellnudge.go`,
so each file's net change is negative; the card lowers both entries to the files' new line counts.
Each new file opens with its own file doc comment naming what it holds.

D8: every existing constructor leaves the broker unset, so every in-process path runs exactly as before and its tests pass unchanged.

`TestRunner_Brokered` (tier0, offline, about 0.15 s) is one table over `fakeBroker`, a scripted listing per poll with the calls it received recorded, and `awaitClock`:
- `Run` with a relative output file sends one `Start` carrying the spec with that file made absolute and the prompt, and answers the recorded result's outcome, strand GUID and run directory;
- a run listed running whose output files exist sends no second `Start` to a later `Run` with the same files, which joins it; a run listed with a recorded result for the same files is not joined, and the later `Run` sends a fresh `Start`;
- two running runs with the same output files refuse a `Run` naming both ids; a `Run` with no output file joins no listed run;
- `RunKind` of a run whose output files exist on disk while the listing holds no result for several polls keeps polling, and returns only once a result with a failed gate verdict is recorded, answering that failed verdict;
- `RunKind` of a run the listing answers as ended with no result fails naming its id;
- a join past its cap fails matching `ErrJoinCapPassed` naming the id and `lym shuttle join`, and `JoinRun` of that id afterwards joins it to its recorded result;
- `AttachIfLive` and `ProbeGated` find a running listed run by its output-file set, and answer not found with no `Start` sent when none matches;
- `StartGated` with gate entries and `Send` each fail matching `ErrNoBrokerRequest`, and the fake records no `Start`, `StartKind`, `End` or `Relaunch` for either;
- `StopStrand` of a listed GUID sends `End` with its strand's name;
- `NewBrokerReed(fakeBroker).Status()` answers each listed strand's GUID, name and liveness as a `StrandStatus`, and `ResolveStrandGUID` finds a listed strand by its full name and fails for a name the listing lacks;
- `RunKind` sends `StartKind` with its kind, target and attempt and answers the recorded answer bytes.
The join's rules guard against landing a failed run as done and against joining a stale run's result, so they carry their rows.

`doc.go` gains the brokered runner, `BrokerReed`, the running match, the join by id and its cap.

**ImpactSummary:** Runner and Run each gain fields whose zero values keep today's behaviour; start, attach, Open, StopStrand, Wait and Stop each gain one brokered branch; the completion-signal tripwire's scanned files and audited returns grow by the brokered exits; five members move unchanged to new files to keep run.go and wait.go under their ratchet; every existing caller builds an unbrokered runner and is unaffected.
