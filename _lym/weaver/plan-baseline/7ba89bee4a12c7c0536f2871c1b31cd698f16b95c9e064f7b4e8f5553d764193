# Card 7 — supervisor-protocol

**Create:**
- `internal/areaengine#Verb`
- `internal/areaengine#VerbBoot`
- `internal/areaengine#VerbAttachScope`
- `internal/areaengine#VerbCapMemory`
- `internal/areaengine#VerbKillScope`
- `internal/areaengine#VerbSlackRelay`
- `internal/areaengine#Request`
- `internal/areaengine#Answer`
- `internal/areaengine#Peer`
- `internal/areaengine#Serve`
- `internal/areaengine#Record`
- `internal/areaengine#ReadRecord`
- `internal/areaengine#WriteRecord`
- `internal/areaengine#Client`
- `internal/areaengine#Dial`
- `internal/areaengine#DialInside`
- `internal/areaengine#Client.Call`
- `internal/areaengine#Client.Close`
- `internal/areaengine#StartRequest`
- `internal/areaengine_test#TestClient`

**Extends:**
- `internal/areaengine/doc.go`

**Uses:**
- `internal/areaengine#SupervisorSocket`
- `internal/areaengine#Rule`

**Intent:** The supervisor's verb protocol and client, and the launcher's start-request protocol, which the host-exit part adds verbs to (Scope: "Exports").

The wire is one JSON object per line over the supervisor's unix socket: a `Request` (its `Verb`, and per verb the worktree, pid, limit, kind, cgroup path, or relay action and its argument),
answered by one `Answer` (ok, a refusal text that names its way forward, and per verb the cgroup path, the rules and tmux socket directory for an attach client, or the relay status), then the connection closes, except an attach that holds it (card 16).
An unknown verb is answered with a refusal naming the verbs served and the way forward: `lym area stop`, then `lym area start`, from a host shell, so the supervisor runs the installed binary; a later part's verb meets an older supervisor with that plain refusal.
`Serve` accepts connections, reads each peer's pid with `SO_PEERCRED` and a pidfd with `SO_PEERPIDFD` into `Peer` (pid and pidfd, -1 when the kernel hands none), and calls the handler; the handler table and verbs are the supervisor's (cards 11, 15, 16, 23).

`Record` is the supervisor record of D3, JSON through `internal/state` (unknown keys tolerated, `PATTERN-tolerant-records`): the supervisor's pid, its scope, every scope it made (name, kind, pid, cgroup path) and every attach client it serves (pid and scope).
`ReadRecord` and `WriteRecord` keep it as `supervisor.json` in the area state directory, under a lock file beside it, with the names as constants.

`Dial` is the host-side client: it reads the record and refuses with no record, naming the way forward `lym area start` from a host shell;
then connects to the supervisor socket, a refused or missing socket naming the way forward `lym area stop`, then `lym area start`, from a host shell, since the supervisor is gone;
and checks before it sends anything that the socket's `SO_PEERCRED` pid is the record's pid, refusing otherwise with the same way forward (D3).
`DialInside` is the in-area client, which cannot read the state directory: it connects to the same socket and checks nothing, since only the supervisor can bind there (D6).
A connect that fails inside names the way forward: the area's supervisor is gone, so run `lym area stop`, then `lym area start`, from a host shell (D3); every in-area caller (cards 14, 15, 23) passes that text on.
`Call` writes one request and reads its answer, bounded by a deadline that is one named constant (verbs that wait longer pass their own).

`StartRequest` is the launcher's start request over its socket pair: the argv, the working directory as a path the launcher enters with `ChdirBeneath` under the hub root, and whether the answer waits for the child's exit;
its answer carries the child's pid or the start error. The first message on the pair carries the ruleset (`[]Rule`) the launcher restricts itself with (card 11).

`TestClient`, tier0, under 0.5 seconds added to one `tier0` run (in-process sockets only, no spawn), the peer check of D3's criterion:
a `Serve` in the test answers a `Call` through `Dial` when the record names this process's pid, and the handler sees this pid as the peer;
with the record naming another pid, `Dial` refuses naming `lym area stop` and the handler sees no request;
with no record, `Dial` refuses; an unknown verb is answered with the refusal naming the served verbs; a record written with an unknown key reads back.

**ImpactSummary:** New exported protocol, record and client in areaengine; no existing code changes.
