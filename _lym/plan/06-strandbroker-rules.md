# Card 6 — The broker's rules: placement, scope and the start spec

**Create:**
- `internal/strandbroker/doc.go`
- `plan:internal/strandbroker#Request` -> `type Request struct`
- `plan:internal/strandbroker#Spec` -> `type Spec struct`
- `plan:internal/strandbroker#Answer` -> `type Answer struct`
- `plan:internal/strandbroker#Record` -> `type Record struct`
- `plan:internal/strandbroker#Worktree` -> `type Worktree struct`
- `plan:internal/strandbroker#BrokeredRun` -> `type BrokeredRun struct`
- `plan:internal/strandbroker#Facts` -> `type Facts struct`
- `plan:internal/strandbroker#Action` -> `type Action struct`
- `plan:internal/strandbroker#GatedKind` -> `type GatedKind string`
- `plan:internal/strandbroker#KindWebster` -> `const KindWebster GatedKind = "webster"`
- `plan:internal/strandbroker#KindLoomStep` -> `const KindLoomStep GatedKind = "loom-step"`
- `plan:internal/strandbroker#KindLoomArbiter` -> `const KindLoomArbiter GatedKind = "loom-arbiter"`
- `plan:internal/strandbroker#KindLoomDriver` -> `const KindLoomDriver GatedKind = "loom-driver"`
- `plan:internal/strandbroker#RelaunchKind` -> `type RelaunchKind string`
- `plan:internal/strandbroker#RelaunchReplay` -> `const RelaunchReplay RelaunchKind = "replay"`
- `plan:internal/strandbroker#RelaunchAccount` -> `const RelaunchAccount RelaunchKind = "account"`
- `plan:internal/strandbroker#RelaunchLoomResume` -> `const RelaunchLoomResume RelaunchKind = "loom-resume"`
- `plan:internal/strandbroker#Place` -> `func Place(ancestry []int, panes []Pane, records []Record, socket string) (Record, error)`
- `plan:internal/strandbroker#Pane` -> `type Pane struct`
- `plan:internal/strandbroker#Decide` -> `func Decide(verb string, caller Record, req Request, facts Facts) (Action, error)`
- `plan:internal/strandbroker#RunRequest` -> `type RunRequest struct`
- `plan:internal/strandbroker#RunResult` -> `type RunResult struct`
- `plan:internal/strandbroker#RunnerVerb` -> `const RunnerVerb = "broker-run"`
- `plan:internal/strandbroker#RunDir` -> `func RunDir(id string) (string, error)`
- `plan:internal/strandbroker#WriteRunRequest` -> `func WriteRunRequest(dir string, request RunRequest, prompt string) error`
- `plan:internal/strandbroker#ReadRunRequest` -> `func ReadRunRequest(dir string) (RunRequest, string, error)`
- `plan:internal/strandbroker#WriteRunResult` -> `func WriteRunResult(dir string, result RunResult) error`
- `plan:internal/strandbroker#ReadRunResult` -> `func ReadRunResult(dir string) (RunResult, bool, error)`
- `plan:internal/strandbroker#TestDecide` -> `func TestDecide(t *testing.T)`

**Extends:**
- `docs/overview.md`

**After:**
- `2-reed-record-pane-ops`

**Intent:**
The pure core of the broker: every rule of D2's placement, D3's request set, D4's scope and D5's start spec, over values of the package's own types, with no I/O.
Card 7's shell gathers the facts and carries out the `Action`; this card's test is the acceptance criterion's broad tier0 test.
The commit carries a `Pattern-Departure:` trailer naming `PATTERN-lym-files` for the broker run directory under the per-user state directory, per the decision record's constraint.

Types:
- `Request` is the JSON body of every verb: `Spec *Spec`, `Gated GatedKind`, `Target` (a worktree name for a start, a strand's full name for `end` and `relaunch`), `Attempt` (a `loom-step`'s arbiter attempt), `Relaunch RelaunchKind`, and `Prompt` (text).
- `Spec` carries, as JSON fields, every `shuttleengine.Spec` field D5 admits (`Role`, `Round`, `RowName`, `Segment`, `ConfigRole`, the model choice's engine, model, effort and version, `PermissionMode`, `OutputFiles`, `PromptEngine`, `HandWrittenPrompt`, `Skills`, `SkipSkillLoadTurn`, `SkillLoadTimeout`, `Advisor`, `ContextCap`, `Interactive`, `QuietHold`, `APIErrorRetries`, `Timeout`, `DeadlineNotice`, `Unawaited`, `EndsWithSession`, `NoCarryOver`, `ForkSubagents`, `KeepPane`, `TranscriptCopied`, `DenyPublish`, `ReadOnly`, `Display`'s anchor),
  and also the fields D5 refuses (`NameOverride`, `Parent`, `ResumeSessionID`, `ResumeRunDir`, `ContextAfterCompaction`, `TurnHookCommand`, `RemoteControlName`, `AllowRawTmux`, `AwaitedShellPrefixes`, `Requires`), so a request setting one is seen and refused rather than dropped as an unknown key.
- `Record` is a strand's identity as the broker reads it: `GUID`, `Name`, `Worktree`, `Starter`, `Socket`, and the binding's `PaneID` and `PanePID` (zero without one); `Pane` is a live pane's id and pid.
- `Worktree` is one worktree of the hub: `Name`, `Path` (the pair's worktree root, `lymcwd.Location.WorktreePath()`, against which shuttle resolves output files), `Slug` (empty in the prime), `Parent` (the worktree name fabric's origin record names as the run's parent), and whether it is a beam.
- `BrokeredRun` is one broker run: `ID`, `Kind`, `Target`, `Attempt`, `OutputFiles`, `Starter`, `RunnerLive`, and its `RunResult` when recorded.
- `Facts` is the rest the rules read: `GOOS`, `Program` (the sender is a program), `Tenting`, `TenterFound` and its absence text, `ProviderEngines` (the engines `shuttleengines` registers, each of which launches an LLM provider session), `Records`, `Worktrees`, `Runs`.
- `Action` is what the shell does: the verb, the target worktree, the starter, the runproc owner (the target's slug, or `runproc.HubOwner`'s value in the prime), the spec, gated kind and attempt, the relaunch kind, the target strand's GUID and binding, a `Join` run id, and the listing for `list`.

`Place` walks ancestry, the peer first, to the first pid that is a pane's pid, and answers the one record whose socket is socket and whose binding names that pane id and pid.
It refuses a peer in no pane, a pane no record binds, and more than one record binding it; a record whose binding pane matches but pid differs refuses as a binding that does not match.
The refusal of a pane no record binds names its way forward: a strand started before identity records were kept has none, so it is started again (D2's bound).

`Decide` refuses, each with an error naming its rule and a way forward:
off Linux and a program sender (D2); a caller role that is neither orch nor a task strand with a slug (D4);
a strand, worktree or run outside the caller's scope, where a task strand lists its own slug's strands, starts only in its own pair's worktree and ends or relaunches only strands whose record names it as starter,
and an orch lists, ends and relaunches the strands of its own worktree and of every worktree whose `Parent` is its own, starts in its own worktree, and starts `loom-driver` in a worktree it parents (D4);
a start in the orch role, a role that fails `agentname.ValidateRole`, an output file outside the target worktree's `Path`, an engine not in `ProviderEngines`, a set refused field, a gated kind outside the four, and a gated start carrying a spec or a prompt (D5);
`start` and `relaunch` with `Tenting` off, naming the session's restart or the host shell (D8);
`start` and `relaunch` with no tenter found, naming the absence text's cause, a lym binary whose path does not resolve or a host off Linux, fixing it and restarting creel's daemon from a host shell, or turning `shuttle.tenting` off (D3);
a `relaunch` whose kind is outside the three, or whose target record holds a binding (D3): every relaunch kind targets the held or unbound strand reed relaunches;
and an `end` whose target record holds no binding, naming the way forward of removing the strand with `lym reed remove` from the host shell, since a held or unbound strand has no pane an `end` may kill.
A gated start whose kind, target and, for `loom-step`, attempt match a run with `RunnerLive` and no result answers that run's id in `Join` and starts nothing (D5).
`list` answers the records and runs in scope, a run whose runner is gone with no result as ended with no result.
The end's and relaunch's binding in the `Action` comes from the target's record, never from reed.json, which no fact carries; card 2's reed test holds that reed then kills that pane and not reed.json's.

`RunDir` is `<per-user state dir>/lymdirs.BrokerRunDirName/<id>`.
`WriteRunRequest` writes `request.json` and the prompt as `prompt.txt` under dir; the runner reads them through `ReadRunRequest`.
`WriteRunResult` writes `result.json`: the outcome, the gate verdict, the kind's answer such as a loom step's envelope, the shuttle run directory, and an error with its way forward; `ReadRunResult` answers it with whether it exists.
All four go through `internal/state`'s JSON writer and tolerant reader; strandbroker is the sole parser of the three files.
`RunnerVerb` is the hidden loom verb the shell spawns (card 7) and loomcli registers (card 8).

`TestDecide` is tier0 and offline, about 0.1 s.
It is one table of callers and requests over hand-built `Facts`, holding the acceptance criterion's cases:
a task strand starts, lists, ends and relaunches within its slug and the strands it started, and is refused another slug's strand, a strand it did not start and a worktree outside its pair;
an orch acts on the strands of a run it parents and is refused one it does not;
a start in the orch role, a caller with no identity record (through `Place`), a program sender, a start spec with an output file outside the target pair or no provider engine, and a `start` or `relaunch` with the switch off are refused;
a `start` that sets `NameOverride`, `Parent`, `ResumeRunDir`, `TurnHookCommand`, `AllowRawTmux` or `AwaitedShellPrefixes`, and a gated start of an unnamed kind, are refused;
a gated `loom-driver` start of a run an orch parents is served, and the same start from a task strand of another slug is refused;
a `start` and a `replay` with the switch on and no tenter found are refused;
a `relaunch` of each kind, `replay`, `account` and `loom-resume`, of a held strand is served within scope;
a gated start matching a live run answers `Join`, and a `loom-step` whose attempt differs starts a run of its own;
and a `list` shows a run whose runner is gone with no result as ended with no result.
`Place`'s rows, through the same table: a record on another socket, a binding whose pane matches but whose pid differs, and two records binding one pane are each refused.
Placement and scope grant a caller what it may act on, so their refusals carry rows.
Each refused row asserts the error names its rule; each served row asserts the action's target worktree, starter, owner and binding.

`doc.go` states the request set, the placement, the scope rules of D2 to D4, the run directory and its three files.
`docs/overview.md`'s package tree gains the `internal/strandbroker` line.

**ImpactSummary:** a new package with no caller until card 7; the only existing file touched is one line of `docs/overview.md`'s package tree.
