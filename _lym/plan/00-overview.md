---
format: 5
approved: false
language: go
---

# Plan: Route every reed call a tented lym verb makes through creel's strand broker

Inside a tent, every lym verb that reaches reed takes its reed access from one seam in shuttleengines, which answers a runner that starts, joins and stops runs through creel's strand broker and a reed view that answers status from `list` and refuses every pane op.
Loom's and webster's gated work runs as the broker's named kinds, creel's own client resolves no parent from the tent, reed's and orch's list, status, remove and stop answer from the broker, and the verbs no request covers refuse naming the host shell.
Outside a tent every verb takes today's in-process path, unchanged.
The broker's verbs, request shapes, host runner and placement are strand-broker-daemon's and outside this plan.

## Card Index

1 — creel-broker-call — creel's client carries a broker call and retries an absent or old daemon under its cap
2 — shuttle-brokered-runner — shuttle's runner runs, joins and stops through a broker inside a tent, and refuses what no request covers
3 — strandbroker-client — strandbroker's client speaks shuttle's Broker, and a brokered run records its strand
4 — reed-access-seam — one seam in shuttleengines chooses the broker inside a tent and today's engine outside
5 — shuttle-gate-through-seam — shuttle's verbs and the gate fixer take reed through the seam, and `lym shuttle join` joins a brokered run by id
6 — batten-burler-weaver-through-seam — batten, burler and weaver take reed through the seam; burler's run refuses in a tent
7 — webster-through-broker — webster takes reed through the seam and runs as the broker's webster kind in a tent
8 — loom-through-broker — loom's step, driver start, resume, tackler and arbiter go through the broker in a tent
9 — creel-parent-from-daemon — creel's daemon resolves a tented post's parent, so the client reads no reed
10 — tented-reed-orch-verbs — reed's and orch's list, status, remove and stop go through the broker in a tent; their other verbs and area's refuse
11 — broker-docs-pattern-tmux — the tented split end to end on tmux, PATTERN-strand-broker and the overview rows

## Shared Decisions

- **Where each half lives.**
  strandbroker imports shuttleengine, so shuttle cannot import strandbroker: shuttle declares its own `Broker` interface in its own vocabulary (card 2), and strandbroker's `Client` implements it over creel's opaque broker call (cards 1 and 3).
  shuttleengines holds the seam but imports neither creel nor strandbroker; a caller hands it `creelcli.BrokerDial(location)`, which builds the client, and the seam calls it only inside a tent (card 4).
  The tented join lives in shuttleengine, reached from its attach entry points, its start and Wait, and its `RunKind` and `Relaunch` (card 2).
- **Gated work in a tent.**
  A gate is a Go value no request carries, so a brokered runner refuses every start with gate entries, naming the host shell (card 2).
  That one refusal covers seat's, weaver's and the dobby's agents' gated starts.
  The decision record's gated kinds are reached at the verb that owns the whole kind: `lym webster run` (card 7), `lym loom step`, loom's driver start and loom's arbiter (card 8), each through `RunKind`; loom's resume through `Relaunch`.
  Burler, seat, bouncer and weaver rows inside a loom step run in that step's host runner, so `internal/seatengine`, `internal/weaverengine`, `internal/shedadapters` and `internal/sheddriver` need no edit: their runner seams reach the brokered runner, or run on the host.
- **The join's verdict and `PATTERN-shuttle-provider-seam`.**
  The entry reads "a negative finish after `allOutputFilesExist`"; D5 has the tented caller take a run as finished only on its recorded result.
  The host runner's own shuttle loop applies the entry's rule before it records a result, so the caller's verdict is that one; the join's own negative exits (ended, absent, capped) are mechanism failures, audited in the completion-signal tripwire, and card 2 carries the `Pattern-Departure:` trailer citing the entry.
- **Joining a run.**
  A brokered start or attach joins only a running run (no result, not ended) with the same non-empty output-file set, compared as absolute paths, so a finished run is never joined twice and an ended one is started again, as D5 names and the added-after-Discussion entry "Brokered attach joins only running runs" rules.
  A finished brokered run is reached only through `lym shuttle join <id>` (card 5), which joins a run by its id, running or finished, as D5's later call does; a join past its keep-warm cap names that id.
- **The strand of a brokered run.**
  A tented `Start` needs its strand's GUID and name, as today's start answers them; the host runner records the strand it started in the broker run directory and `list` carries it (card 3), so no tent matches strands to runs by guesswork.
- **Ratcheted files.**
  `internal/shuttleengine/run.go` and `wait.go` may only shrink, so card 2 moves whole unchanged members out to new files to pay for its branches and lowers both ratchet entries.
  `internal/loomcli/wiring.go` may only shrink too, so its in-process runner stays and loom's tented branches reach the broker through `pairShuttleRunner` (card 8).
- **Standalone wirings.**
  burlercli/wiring.go:210 and webstercli/wiring.go:336 build detached runners over a directory outside any hub, where no broker exists; inside a tent burler's run refuses (card 6) and webster's standalone wiring refuses (card 7), both naming the host shell.
- **Reed's and orch's verbs in a tent.**
  As the added-after-Discussion entry "Tented list, status and remove go through the broker" rules, `lym reed list`, `status` and `remove` and `lym orch status` and `stop` take the seam inside a tent, answer from the brokered `Reed`'s list and end a strand through the brokered runner's `StopStrand` (card 10).
  Only the verbs whose reed work no broker request covers refuse, naming the host shell: reed's attach, window, follow and server verbs, area's `attach-client` and `place-window`, and orch's `watch`, `move-account` and `remote-control-on`.
  Orch's hook and record verbs stay wired, since the orch's own session runs some of them from its hooks inside its tent and none reaches reed's server.
- **No reed read by creel's client.**
  The tented `post --parent` sends the parent request to the daemon, which resolves the receiver and its liveness on the host (card 9); creel's other client verbs read no reed.
  `orchroute.Live`, which loom's tented decision verbs read, answers from files inside a tent (card 9).
- **Reed sites no card routes.**
  The decision record's Scope names the packages this part changes; the inline reed builders a search finds outside them (tendercli, pairteardown, adoptcli, hubgeom, slackcli) and batten's host-driven arm go to a board note card 11's run files, never into a card.
  The search also finds sites inside this part's packages that no card routes (`lym area boot-session`'s builder and loom's `wire`), which the note names too.
- **Tests.**
  The pure join, the seam's choice, the client mapping and creel's retry carry tier0 tests (cards 1 to 4); the daemon-side parent resolve a tier1 subtest (card 9); the whole split the tier2 tmux test (card 11), whose in-pane broker requests go through a test-only helper in creelcli's `TestMain`.
  The caller wiring cards add no test: outside a tent they build what each caller built inline, so the existing tests hold D8 unchanged.
  Card 10's routed reed verbs are driven from a tented pane by card 11's tmux test, and card 2's rows hold the brokered `Status`, `ResolveStrandGUID` and `StopStrand` they forward to.
  Orch's tented `status` and `stop` wiring rests on review, since a tented orch pane needs an orch session card 11's hub does not run, and neither path can lose data or corrupt a record (card 10).
  The gated half of "output files exist while the gate fails" and a gated run's ended-run failure are held by card 2's `RunKind` rows, since a stub provider never runs a gated kind to written outputs nor keeps one running; the tmux test reads a gated kind's failed verdict from `list` through `loom step`.
- **tier0 budget.**
  The cards' tier0 estimates sum to about 0.6 s: card 1 0.1, card 2 0.15, card 3 0.3, card 4 0.05; card 8's added case costs no time to speak of.

## PATTERN changes

- `PATTERN-strand-broker` — adds: Reaching reed's tmux server from a tent: via creel daemon's strand broker, for the caller its pane's identity record names; start, list, end or relaunch in scope; no caller text, keys or command line; a tent reaching a tmux socket or writing its guard directories is refused. (test)
