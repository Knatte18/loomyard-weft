# Route every reed call a tented lym verb makes through creel's strand broker

`tented-verbs-via-broker` · Task · feature, shuttle, creel, loom, webster, shed, arbiter, burler, gate, weaver, batten, reed, orch, docs, pattern · running · Plan-Burler-Review · plans ahead of strand-broker-daemon

Decision record: [Sketch](decision-tented-verbs-via-broker.md)

Depends on: [`strand-broker-daemon`](design-strand-broker-daemon.md)

Filed from the Sketch `tmux-verbs-outside-tent`.

Takes: the broker verbs, request and result shapes, and host runner strand-broker-daemon lands. D6 whole: one reed-access seam, built in shuttleengines where callers now build `reedengine.New` and `shuttleengine.NewRunner` inline (shuttlecli/cli.go:144, gatecli/cardfixer.go:143, burlercli/wiring.go:143 and 210, weavercli/wiring.go:47, webstercli/wiring.go:201 and 336, loomcli/looparm.go:212, battencli/drive.go:569 and cancelcmd.go:595), choosing the broker client inside a tent (`tenting.Inside`, tenting.go:255) and today's engine outside; `Attach`, `AttachIfLive`, `AttachIfLiveGated`, `AttachGated` and `ProbeGated` (attach.go:42-80) becoming D5's join inside a tent; the Scope's verbs served: `lym shuttle await-forks` (its one reed call answered by `list`), `run`, `agent` and `open` and loom's tackler by ungated `start`, webster's run, loom's steps, arbiter and LLM driver start by their gated kinds, burler inside a loom step by `loom-step`, and `lym gate test`'s fixer handoff (gatecli/detachfixer.go); refusals naming the host shell for seat's, weaver's and the dobby's agents' gated starts, a standalone `lym burler run`, and reedcli's, areacli's and orchcli's attach, window and follow verbs; creel's client making no reed read inside a tent, `post --parent`'s `orchroute.Live` read included. D1's step here: a tented verb retries an absent or old daemon under its keep-warm cap, then fails naming the dobby and the host shell's creel start. D3's step here: the broker client in creelengine's client. D5's steps here: the tented verb joins by run id or output-file set from `list`, takes a run as finished only on its recorded result, exits at its keep-warm cap naming the run, and fails naming a run `list` answers as ended with no result. D8's step here: outside a tent every verb reaches reed in-process as today. The tmux-tier test runs under `tmuxkit.Main`; the docs and PATTERN-strand-broker on the whole split land here.
Delivers: every lym verb a tented session runs reaching reed only through creel's broker or refusing with the host shell as the way forward; the tented join and its keep-warm waits; the tmux-tier test; the creel and reed rows of `docs/overview.md`; PATTERN-strand-broker in PATTERN.md with its background file.
Exports: the shuttleengines reed-access seam, whose production callers are every caller package listed in this part; creelengine's broker client calls, whose production caller is that seam in this part; the tented join, whose production callers are shuttleengine's attach entry points in this part.

The part changes these packages:

- internal/shuttleengine (about 520 changed lines)
- internal/shuttleengines (about 100 changed lines)
- internal/creelengine (about 150 changed lines)
- internal/creelcli (about 60 changed lines)
- internal/orchroute (about 40 changed lines)
- internal/shuttlecli (about 110 changed lines)
- internal/webstercli (about 60 changed lines)
- internal/loomcli (about 140 changed lines)
- internal/shedarbiter (about 40 changed lines)
- internal/sheddriver (about 40 changed lines)
- internal/shedadapters (about 40 changed lines)
- internal/seatengine (about 50 changed lines)
- internal/burlercli (about 50 changed lines)
- internal/weavercli (about 40 changed lines)
- internal/weaverengine (about 30 changed lines)
- internal/gatecli (about 60 changed lines)
- internal/battencli (about 90 changed lines)
- internal/reedcli (about 50 changed lines)
- internal/areacli (about 25 changed lines)
- internal/orchcli (about 30 changed lines)
- internal/strandbroker (about 450 changed lines)
- docs (about 50 changed lines)
- pattern (about 60 changed lines)
