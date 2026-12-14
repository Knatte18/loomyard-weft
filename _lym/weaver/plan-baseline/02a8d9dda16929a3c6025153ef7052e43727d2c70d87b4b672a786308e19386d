# Card 6 — broker-git-verb

**Create:**
- `plan:internal/creelengine#VerbBrokerGit` -> `const VerbBrokerGit = "broker-git"`
- `plan:internal/creelengine#afterAcceptWayForward` -> `func afterAcceptWayForward(verb string) string`
- `plan:internal/strandbroker#Handler.gitFacts` -> `func (h *Handler) gitFacts(caller Record, facts *Facts, req Request) (*fabricengine.HostGit, *lymcwd.Location, error)`
- `plan:internal/strandbroker#Handler.runGit` -> `func (h *Handler) runGit(action Action, host *fabricengine.HostGit, location *lymcwd.Location, facts Facts) Answer`
- `plan:internal/strandbroker#hostGitOpOf` -> `func hostGitOpOf(req *GitRequest) fabricengine.HostGitOp`
- `plan:internal/strandbroker#Client.Git` -> `func (c *Client) Git(req GitRequest) (GitAnswer, error)`
- `plan:internal/creelcli#GitBroker` -> `func GitBroker(location *lymcwd.Location) (*strandbroker.Client, error)`

**Edit:**
- `internal/creelengine#IsBrokerVerb`
- `internal/creelengine#Client.Broker`
- `internal/creelengine/doc.go`
- `internal/creelengine_test#TestDaemon_Lifecycle`
- `internal/strandbroker#brokerVerbOf`
- `internal/strandbroker#Handler.Serve`
- `internal/strandbroker#Handler.carryOut`
- `internal/strandbroker_test#TestClient_SpeaksTheBrokerVerbs`
- `internal/creelcli#BrokerDial`
- `internal/creelcli#serveDaemon`
- `docs/overview.md`

**Extends:**
- `internal/strandbroker/doc.go`
- `internal/creelcli/doc.go`

**Uses:**
- `internal/creelengine#VerbBrokerStart`
- `internal/strandbroker_test#recordingBroker`
- `internal/strandbroker_test#serveBroker`
- `internal/fabricengine#OpenHostGit`
- `internal/fabricengine#HostGit.Close`
- `internal/fabricengine#ReadHostGitFacts`
- `internal/fabricengine#RunHostGitOperation`
- `internal/gitexec#StopReflogs`
- `internal/strandbroker#checkGitRequest`
- `plan:internal/strandbroker#gitCallerScope`

**After:**
- `4-fabricengine-host-git-request`
- `5-strandbroker-git-rules`

**Intent:**
creel's daemon gains the git broker verb beside `start`, `list`, `end` and `relaunch` (D5), and the daemon runs the operation itself and answers git's exit status, stdout and stderr.

**creel.** `VerbBrokerGit` joins the broker verbs in `protocol.go`, and `IsBrokerVerb` admits it, so the daemon hands it to its `Broker` with the bytes unread, as every broker verb.
`Client.Broker`'s failure for an exchange that drops or passes its cap after the request was written takes its way forward from `afterAcceptWayForward(verb)`:
for `VerbBrokerGit`, that the operation may have landed, so check with `git log` and `git status` before a retry; for every other verb the text it names today, a list of the runs or `lym shuttle join <id>`.
The retry of an absent or old daemon, its cap and its failure naming the dobby and a host shell's creel verb are unchanged, and the shim never falls back to the real git (D5).
`doc.go`'s paragraph on that failure names the per-verb way forward, and its sentence listing the broker verbs (broker-start, broker-list, broker-end and broker-relaunch) gains broker-git.
`docs/overview.md` lists the same verbs twice, in the package-tree line for `internal/creelengine/` and in the creel module's sentence on the daemon's socket, and both gain `broker-git`.

**The handler.** `brokerVerbOf` maps `VerbBrokerGit` to `VerbGit`, and its refusal's way forward names git.
For the git verb, `Serve` places the caller as for every verb, then runs `gitCallerScope` and `checkGitRequest` (card 5) and answers either refusal before anything is opened,
so no caller `Decide` would not scope, a prime caller included, and no malformed body, unknown op, `:` pathspec or pathspec leaving the root reaches `gitFacts`; then it calls `gitFacts` before `Decide`:
it finds the caller's worktree among the facts' worktrees by its identity record, resolves its location with `lymcwd.NamedWorktree`, opens a `HostGit` with `OpenHostGit`, and fills `facts.Git` with `ReadHostGitFacts`.
A missing or unapproved host-git policy is `OpenHostGit`'s refusal, which `Serve` answers as the request's refusal with nothing changed, its way forward copying and approving the policy from a host shell (D7).
`Serve` closes the `HostGit` on every return path.
`carryOut` sends an admitted git action to `runGit`, which runs `RunHostGitOperation` over `hostGitOpOf`'s operation and answers `Answer{Git: &GitAnswer{...}}` from its result.
`hostGitOpOf` maps the wire request onto `fabricengine.HostGitOp`, the mode onto its `ResetMode`.
Every git verb served, refused or run, logs one line through `logger.Warn`, `strand broker: served a git operation`, naming the caller, the operation and the outcome (the exit status or the refusal's rule), which the daemon's log holds (D7).
It is Warn because `runDaemon` sets `logger.SetVerbosity(0)`, whose threshold drops every Info line, so an Info line would never reach `daemon.log`; the line's doc comment says so.

**No reflog through a link.** Per `tent-git-host-runs`' added entry "Host git writes no reflog and follows no planted link", `serveDaemon` calls `gitexec.StopReflogs()` before `creelengine.Run` and defers its restore, so no git the daemon starts creates a reflog;
The switch covers every git the daemon starts itself, its commits of the hub's event record in Bolt included (`daemonOptions`' `RecordEvent`, `boardengine.RecordEvents`):
those create no new reflog and still append to one that exists.
This card accepts that effect, since the switch is process-wide with one restore and the daemon serves exchanges concurrently.
git still appends to the own branch's reflog that exists, which D6's trusted reflog reads (D7's mark).

**The client.** `Client.Git` sends `Request{Git: &req}` as `VerbBrokerGit` and answers the answer's `Git`.
An answer with none is a fail-loud wiring guard with no way-forward text and no test: a daemon older than the verb answers `creel: unknown verb`, which `Client.Broker` retries and then fails as unreachable, so only a handler bug reaches it.
`GitBroker(location)` builds the `*strandbroker.Client` for the hub of location as `BrokerDial` does, with the keep-warm cap of the caller's strand as its retry cap;
`BrokerDial` calls it, so the two build the client in one place.
The shim (card 8) dials it.

**Tests.** `TestClient_SpeaksTheBrokerVerbs`, tier0, gains a row: `Client.Git` sends the git verb with the request's op, pathspecs, message and target, and answers the recording broker's `GitAnswer`.
`TestDaemon_Lifecycle`'s row `BrokerCallRetriesAbsentOrOldDaemonUnderItsCapAndFailsAtOnceOnAnythingElse` gains a subtest: a git verb whose connection drops after the write fails at once naming `git log` and `git status` and not `lym shuttle join`.
The row's `brokerCall` closure, which sends `VerbBrokerStart` today, takes the verb as a parameter, its existing subtests passing `VerbBrokerStart`.
They add about 0.1 seconds to a tier0 run.
The handler's git path is held end to end by card 11's tier-2 test, the daemon's log line included.

**ImpactSummary:** One new verb through creel and the handler; the drop message of the four strand verbs keeps its text through the per-verb function; `BrokerDial` delegates to `GitBroker` with the same cap; the daemon stops reflog creation for every git it starts itself, its event-record commits included.

**Commit:** 6: Serve the git broker verb in creel's daemon
