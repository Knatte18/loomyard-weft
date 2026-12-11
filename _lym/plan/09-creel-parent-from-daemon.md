# Card 9 — Creel's daemon resolves a tented post's parent, so the client reads no reed

**Create:**
- `plan:internal/orchroute#ParentOf` -> `func ParentOf(location *lymcwd.Location, strand string, live func(worktree *lymcwd.Location) (bool, error), now time.Time) (Receiver, error)`
- `plan:internal/creelcli#parentPostRouting` -> `func parentPostRouting(ctx context.Context) (receiver, fallback string, daemonResolves bool, err error)`
- `plan:internal/creelcli#daemonParentReceiver` -> `func daemonParentReceiver(hubPath string, live func(worktree *lymcwd.Location) (bool, error)) func(sender creelengine.Sender) (string, string, error)`

**Edit:**
- `internal/orchroute#Live`
- `internal/creelengine#Request`
- `internal/creelengine#Response`
- `internal/creelengine#Options`
- `internal/creelengine#daemon.dispatch`
- `internal/creelcli#parentReceiver`
- `internal/creelcli#postCmd`
- `internal/creelcli#daemonOptions`
- `internal/creelcli#rig`
- `internal/creelcli#rig.startDaemon`
- `internal/creelcli#TestCreelCLI`

**Extends:**
- `internal/orchroute/doc.go`
- `internal/creelengine/doc.go`
- `internal/creelcli/doc.go`

**Uses:**
- `internal/orchroute#Asker`
- `internal/orchroute#RunPostReceiver`
- `internal/orchroute#Receiver`
- `internal/creelengine#Sender`
- `internal/creelcli#NewHubDelivery`
- `internal/creelcli#clientSeam`
- `internal/creelcli#runCreel`
- `internal/lymcwd#ResolveWorktree`
- `internal/agentname#TaskSlug`

**Intent:**
D6: creel's own client verbs make no reed read inside a tent; creel's daemon resolves a post's recipient and liveness itself, `post --parent`'s `orchroute.Live` read included.

`orchroute.ParentOf` is the one rule `parentReceiver` applies today after it resolves the location (`internal/creelcli/parentreceiver.go:33-44`), moved so the daemon can apply it too:
`Asker` over live, the refusal naming `post` to a strand by name when no orch strand is recorded, the run as the strand's task slug or the worktree's name for an empty strand, and `RunPostReceiver` at now.
`parentReceiver` keeps its location resolve and calls `ParentOf` with `LYM_STRAND_NAME` and `seam.live`, so its answers and refusal text are unchanged outside a tent.

`creelengine.Request` gains `ToParent bool` (`json:"toParent,omitempty"`), `Response` gains `Receiver string` (`json:"receiver,omitempty"`), and `Options` gains `ParentReceiver func(sender Sender) (receiver, fallback string, err error)`.
`dispatch`'s post, for a request with `ToParent` set, resolves the receiver and fallback through `ParentReceiver` from the sender the daemon placed, posts to it as any post, and answers the receiver in `Response.Receiver`.
A nil `ParentReceiver` refuses such a post naming the daemon's missing parent wiring, a fail-loud wiring guard: `daemonOptions` always fills it.

`daemonParentReceiver` is creelcli's filler: for a strand sender it finds the sender's strand by name in `NewHubDelivery(hubPath, reedengine.Outside{}).Strands()` and resolves that strand's worktree;
for an EXTERNAL sender it resolves the worktree of the claim's working directory.
A program sender never sets `ToParent`, since only `postCmd` does and its claim names no program (`claimFor`), so a program sender there is a fail-loud wiring guard naming the program, which takes no reaching test.
It then answers `ParentOf` over live, the sender's name as the strand, and the current time.
`daemonOptions` fills `ParentReceiver` with it over `orchroute.Live`; the daemon runs outside every tent, so its reed read is the host's.

`postCmd` with `--parent`, inside a tent (`tenting.Inside`), sends the post with `ToParent` set and no receiver or fallback, and prints `Response.Receiver` as the receiver field; outside a tent it resolves the receiver through `parentReceiver` as today.
`internal/creelcli/cli.go` sits near `PATTERN-file-length`'s cap, so the tented branch there is one call of `parentPostRouting`, in `internal/creelcli/parentreceiver.go`, which answers no receiver and no fallback with `daemonResolves` true inside a tent and `parentReceiver`'s answer with it false outside.
What it lets through: a tented post reaches the parent its sender's worktree resolves to on the daemon's side; bounded by the daemon's own sender placement, the same mail placement strand-broker-daemon's D9 note names.

`orchroute.Live` is also read inside a tent by loom's `decision` and `parent-review` verbs, through `orchcli.OrchLive` in `decisionParent` (`internal/loomcli/decision.go:1788`, `internal/loomcli/parentreview.go:321`), which a tented task agent runs to post to its parent.
Inside a tent (`tenting.Inside`) `Live` therefore reads no reed server: it answers live for a worktree whose orch state records a strand that the worktree's `reed.json` still holds (`holdsOrchStrand`, a file read), and down otherwise.
That is the rule `Destination` already applies to its start worktree, since creel holds the mail of a down orch and delivers it once the orch is live; the walk up a beam chain from a tent may then stop at a held orch where the host would pass a down one.
Outside a tent `Live` reads reed's status as today, and the daemon, which runs outside every tent, keeps the host's reading for every post it routes.

`rig` gains `parentLive`, a liveness function the test sets, and `rig.startDaemon` fills `Options.ParentReceiver` with `daemonParentReceiver` over the hub and a closure reading `parentLive` at call time.
`TestCreelCLI` (tier1) gains a subtest beside its `post --parent` subtests, not parallel since it sets `LYM_TENTED`:
with the beam's orch recorded as the existing beam subtest records it, `r.parentLive` answering that beam live, and `seam.live` replaced by a function that fails the test when called,
`post --parent` from the beam's worktree exits 0 with the beam's orch as its receiver.
It holds that the tented client makes no liveness read of its own, which the post's routing would otherwise silently take from the tent.
The existing `post --parent` subtests run untented and pass unchanged.

`Live`'s tented branch is reached by that subtest's own `post --parent` only through the daemon's host reading, so it rests on review, as the decision record's review criterion on verbs inside a tent does.

`doc.go` of orchroute names `ParentOf` and `Live`'s tented reading; creelengine's names `ToParent` and the `ParentReceiver` seam; creelcli's names the tented `post --parent` and the daemon's filler.

**ImpactSummary:** Request, Response and Options each gain one optional field that only a tented post sets or reads; dispatch's post gains one branch; parentReceiver's rule moves unchanged into orchroute; orchroute.Live gains a tented branch read by loom's decision and parent-review callers; every untented post and reading is unchanged.
