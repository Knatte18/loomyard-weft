# Autonomy module core: dispatch, run-post reroute, mail to the orch and reply relay

`autonomy-core` · Task · feature, dobby, creel, orch, arbiter, burler, loom, webster, reed, docs, stencil · running · Code-Burler-Review

Decision record: [Sketch](decision-autonomy-core.md)

Filed from the Sketch `autonomy-module`.

Takes: The Sketch's D1 to D4. Builds D1 whole: the module run once a tick by every dobby, its item kinds and dispatch asking stopclass.Decide per item at the level read when it takes the item, the lym-settle hub events, and the hand-off of every dobby Post seam to the orch (RunNoticeDeps.Post, KnockOffDeps.Orch, TriageDeps.Post, IntakeDeps.Post, GateHoldDeps.Post, ReportDeps.Post, RunWatchDeps.Post, landing, piecer and triage-agent lines) with ErrNoOrchStrand kept. Builds D2 whole, D3 whole (the autonomy-route row, the orchroute rule over Asker, FromPair, From and Destination, PostTags.Run on every orchcli notice path for a run including NotifyAsker's and NotifyFrom's callers in burlercli, loomcli, webstercli, reedcli and adoptcli and beamcli's two empty-tag NotifyRunFrom sites, creel's program-held open question, program settle-unanswered verb, hold mark and Fallback sweep) and D4 whole (the forward file with its instruction stencil per item kind and verdict under contracts/stencils/autonomy, the quoted original, and the relay record through internal/state). Executors for D6, D8, D10 and D11 are not built here: their items reach the orch through D4 under the rows as they read today. Plan note: orchroute already imports hubgeom, which imports dobbyengine, and creelcli imports orchroute, so StaleAfter and the tick-record reader must sit where orchroute can import them without reaching creelcli; the plan fixes that seat.
Delivers: Every level-dependent line for a run reaches the orch only through the module's one-line [autonomy] mail naming a file, at halts and full; the orch's reply reaches the asker as the module's reply; a dead, stale or stuck module falls back to the orch as at off through creel's Fallback sweep.
Exports: autonomyengine's module and its tick (production caller: beamcli's dobby wiring, in this part); autonomyengine.StaleAfter and the tick record (read by orchroute's rule, in this part); PostTags.Fallback (set by orchroute, read by creel's sweep, in this part); creel's program settle-unanswered and hold-mark verbs and GoClient.Reply (called by the module, in this part); stopclass's autonomy-route row (asked by orchroute, in this part)

The part changes these packages:

- internal/autonomyengine (about 1500 changed lines)
- internal/creelengine (about 700 changed lines)
- internal/creelcli (about 180 changed lines)
- internal/orchroute (about 300 changed lines)
- internal/orchcli (about 60 changed lines)
- internal/burlercli (about 10 changed lines)
- internal/loomcli (about 10 changed lines)
- internal/webstercli (about 10 changed lines)
- internal/reedcli (about 10 changed lines)
- internal/adoptcli (about 15 changed lines)
- internal/dobbyengine (about 250 changed lines)
- internal/beamcli (about 250 changed lines)
- internal/stopclass (about 40 changed lines)
- docs (about 5 changed lines)
- contracts/stencils (about 30 changed lines)
- contracts/stencils/autonomy (about 250 changed lines)
