# lym sandbox from a tent: the sandbox broker request, placement and docs

`sandbox-verb-broker` · Task · feature, creel, drift, shuttle, pattern, docs · starting · Worktree-Create

Decision record: [Sketch](decision-sandbox-verb-broker.md)

Depends on: [`sandbox-verb-host`](design-sandbox-verb-host.md)

Filed from the Sketch `loomyard-tenter-grants-lyt`.

Takes: the Sketch's decision record whole, and sandbox-verb-host's judge, runner and typed request in internal/sandboxhub. Code facts the record does not state: the closed request set is the Verb* consts at internal/strandbroker/request.go:11; a new request touches creelengine/broker.go (VerbBroker* and IsBrokerVerb), strandbroker request.go, decide.go (Decide's switch), handler.go (brokerVerbOf, carryOut), handlereffects.go, client.go and doc.go; the caller is placed by Place (place.go:15) from readPeer's SO_PEERCRED and pidfd; the keep-warm cap is resolved in creelcli/brokerdial.go:34 and bounds each exchange in creelengine/brokercall.go; the creel server tracks no child today, so the daemon's wait on and end of live sandbox children at its stop is new; TestDecide at decide_test.go:106 is table-driven; the smoke test is TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker in creelcli/smoke_broker_test.go, tier 2, one hub today; drift defer's caller check is callerBy and checkParentCaller in internal/driftcli/amend.go:110-152, with tendercli.refuseCaller (cli.go:65) as the model. strandbroker importing sandboxhub must stay cycle free and import no CLI package.
Delivers: D2, the broker half: the sixth request `sandbox` carrying the typed fields alone, admitted only for a placed task strand whose own hub lists the target, judged by sandboxhub.Permits on the placed name, with a caller in the prime, an orchestrator, a program sender, a peer in no pane and the caller's own hub refused, and the request handled by sandbox-verb-host's judge and runner on the host. D1, the tented half: `lym sandbox` inside a tent sends the request to its own hub's creel daemon and prints what the host answers, exiting with the child's status. D7, the daemon half: the daemon waits on each sandbox child and ends its live children at its stop, and an exchange that passes the keep-warm cap after acceptance fails naming the row's read to check before a retry. D3's drift defer permit: callerBy and checkParentCaller check the reach first and ask sandboxhub.RunMayWrite only for a call the reach refuses, a failed permit read refusing with its cause, the deferral naming such a caller as the run's parent; driftcli/doc.go's Amend and defer section says so; drift amend unchanged. The PATTERN-strand-broker change in PATTERN.md and pattern/PATTERN-strand-broker.md, the grants.yaml header naming the `lym sandbox` route, and docs/overview.md's creel.sandbox_hubs text naming `lym sandbox`.
Exports: strandbroker's sandbox verb, request and answer types and the client method, whose production caller is internal/sandboxcli's tented path in this part; creelengine's broker verb constant, read by creelengine's IsBrokerVerb and strandbroker's handler in this part.

The part changes these packages:

- internal/strandbroker (about 450 changed lines)
- internal/creelengine (about 140 changed lines)
- internal/creelcli (about 420 changed lines)
- internal/sandboxcli (about 100 changed lines)
- internal/driftcli (about 100 changed lines)
- pattern (about 25 changed lines)
- . (about 2 changed lines)
- internal/tenting/agentpolicy (about 5 changed lines)
- docs (about 10 changed lines)
