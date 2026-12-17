```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: find everything outside the touched lines that the diff's changes leave wrong.

**Per change, the set found and whether it is covered**

- **`creelengine.Broker.Serve` gains `ctx`.** Every implementer is updated: `strandbroker.Handler.Serve`, `recordingBroker` in `creelengine/server_test.go` and `recordingBroker` in `strandbroker/client_test.go`. A search found no other implementer; `farmwire.Mux.Serve` is unrelated. The one caller, `daemon.serveBroker`, is updated, and so is the `creelengine/doc.go` Broker section. Covered.
- **`creelcli.GitBroker` renamed to `BrokerClient`.** The callers in `brokerdial.go`, `hostrecords.go`, `gitshimcli/cli.go` and `gitshim/testmain_test.go` are updated, and so is `creelcli/doc.go`. A grep of internal, cmd, docs and pattern finds no `GitBroker` left. Covered.
- **New verb `VerbBrokerSandbox` / `broker-sandbox`.** `IsBrokerVerb`, `brokerVerbOf`, `afterAcceptWayForward`, `creelengine/doc.go` and `strandbroker/doc.go` are updated. Two lists in `docs/overview.md` are not: lines 441 and 1264 still name only the five old broker verbs. Not covered: finding 1.
- **`sandboxhub.readFacts` exported as `ReadFacts`.** The callers are `Admit` and the strandbroker handler. A search finds no remaining `readFacts`. Covered.
- **`lym sandbox` inside a tent now forwards instead of refusing.** The `sandboxcli` doc.go and help text are updated. No test in `sandboxcli` or `sandboxhub` asserts the old refusal. `sandboxhub/doc.go` now says the tented route goes through the broker, and the overview's `sandboxcli` line is updated. Covered.
- **Strand broker request set grows from five to six.** `strandbroker/doc.go`, `pattern/PATTERN-strand-broker.md` and the overview's `strandbroker` module line are updated. Covered, except the creelengine lines in finding 1.
- **Declared PATTERN change, `PATTERN-strand-broker`.** The `PATTERN.md` line in the diff matches the declared text word for word, and the background gains a sandbox section that names `TestDecide`, `TestClient_SpeaksTheBrokerVerbs` and the smoke test. Landed.
- **`grants.yaml` header.** It names the `lym sandbox` route. `PATTERN-tent-exits` and `PATTERN-tent-git-writes` carry no list of reachable routes that would need the change. Covered.
- **Commit messages.** The range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and the message text agrees with the diff. Nothing to judge.

**Findings**

1. **MEDIUM, consistency, `docs/overview.md:441` and `docs/overview.md:1264`.** The overview's `internal/creelengine` module line and its creel paragraph still list the daemon's broker verbs as `broker-start`, `broker-list`, `broker-end`, `broker-relaunch` and `broker-git`. The diff adds `broker-sandbox` in `creelengine/protocol.go`, `IsBrokerVerb` and `creelengine/doc.go`, but leaves both overview lists without it, and it edits other lines of the same file.
   - Evidence: `docs/overview.md` lines 441 and 1264 as read; the diff's `creelengine/protocol.go` hunk adds `VerbBrokerSandbox = "broker-sandbox"`.
   - Fix: add `broker-sandbox` to both lists.

**Tool calls**
1. Grepped for other `Serve` implementers, old request-set wording, the removed tent refusal and `readFacts` callers. My context held only the diff's own call sites.
2. Grepped for broker-verb lists written with backticks in docs and Go, pattern and docs files naming the broker or sandbox, and sandbox tests mentioning tents. The first grep's pattern missed the backtick form.
3. Read `docs/overview.md` lines 1258–1275 and the broker and sandbox mentions in the pattern files, to confirm the stale paragraph and rule out the pattern files.

I created no throwaway repository.
