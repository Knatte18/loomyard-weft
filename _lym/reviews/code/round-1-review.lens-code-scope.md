```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the goal points and the Added-after-Discussion entries of the decision record (there is no plan).

**Decisions (goal points under `## Goal`, then the added entries)**
- G1 is D8's status record: a writer called at every peer-run change, in a directory `lymdirs` names for each mode, masked from every runner.
  - Built by C1.
- G2 is `lym farm watch` rendering the record at most once a second.
  - Built by C2.
- G3 is the setup work:
  - the peer setup script makes the status directory (C3);
  - on a farm-only machine, a `lym farm watch` window is kept beside `lymfarm SSH` (C4, which is done by another script; see F1).
- G4 is the hub view:
  - `gate-runs` groups the peer runs by sending machine and hub;
  - the farm panel lists the D1 record's peers.
  - Both built by C5.
- G5 is D9: release frames over every peer link in both directions, and a peer of another build takes no runs.
  - C6 and C7 build part of it.
  - The farm-user serving side is not built (see F2).
  - "A peer of another build takes no runs" already holds at base. The diff only documents it, which matches "as a farm of another build does today".
- G6 is D10, the docs and glossary.
  - `docs/gate-farm.md` is covered by C8.
  - The glossary-core **peer** line is C9.
  - The **peer** and **farm** lines were already in `glossary.md` at the base: `git show f1b57e31a:internal/heddleengine/glossary.md` has them at lines 56–57, added earlier in b461454af. So no change is owed there.
- A1 (arbiter) and A2 (parent) accept the OSL46 user-namespace gap. Neither asks for a change, and the diff makes none.

**Changes**
- C1: the status record. Covers `farmserve/peerruns.go`, the `numbers` field and `freeNumbersLocked` in `scheduler.go`, `connectionCaller`/`callerNames` in `peers.go` plus its caller in `connection.go`, `serve.go`'s mask and its `keepPeerRuns`/`readyStatusDir` wiring, the `farmserve/doc.go` status-record section, the `lymdirs` constants and `doc.go`, `farmownuser.go`'s `StatusDir`, and the tests in `peerruns_test.go`, the ramroot integration test and the own-user integration test. Traces to G1 and Exports.
- C2: `cmd/lym/farmwatch.go`, the watch mode in `farm.go` (mode, usage, doc and `-test-root` status dir), and `farmwire.WatchMode`. Traces to G2.
- C3: the `install -d -m 0755 … /var/lib/lymfarm-status` step in `peerengine/setup.go`, with its `doc.go` line and integration-test line. Traces to G3.
- C4: `gatecli/farmssh.go` step 9 (the watch window), the `farmdoc.go` line, and `farm_test.go`. Traces to G3.
- C5: `hubview` `gateruns.go`, `farm.go`, `hub.go`, `doc.go`, both templates and `view.css`; `viewcli` `farm.go` and `hubs.go`; their tests. Traces to G4.
- C6: `farmlisten` `accept.go`, `release.go`, `doc.go` and `release_test.go`, so that offers wait instead of being dropped. Traces to G5: it keeps one stalled peer from blocking release offers from other peers.
- C7: `farmserve/installedrelease.go` and its integration test, the `installed` path in `update.go`, the `followInstalled` start in `serve.go`, the `farmserve/doc.go` lines, and the `daemonwakeups_test.go` entry. Traces to G5, and to D9's tier1 acceptance criterion for the direction away from the deploying machine.
- C8: `docs/gate-farm.md` (peers, watch, releases), `docs/hub-view.md` and `docs/overview.md`. G6 traces to D10; the rest is forced by C1, C2, C5 and C7.
- C9: the `glossary-core.md` **peer** line. Traces to G6.
- C10: `pattern/` edits. `gate-farm` (mask clause) and `lym-files` are forced by C1, `lym-release` by C6 and C7, `daemon-wakeups` by C7, and `cli-cobra` by C5's new `viewcli` imports.

No change is unrequested scope: every change traces to a goal point or is forced by a traced change.

**Findings**

- **F1 — LOW, class `decision`.** The watch window is opened by the Windows farm setup script, not the peer setup script.
  - Location: `internal/gatecli/farmssh.go` step 9 (diff 006, lines 83–89).
  - The amended entry's Delivers line says "the peer setup script making the status directory and, on a farm-only machine, keeping a `lym farm watch` window beside the `lymfarm SSH` window".
  - The commit e0eaebf4 message and the summary's "Design decisions" explain why: programs inside the distribution cannot start a Windows window.
  - The outcome the operator asked for is delivered, but by a different script than the entry names, and no `Added after Discussion` entry records this.
  - Fix: leave the code in place and defer to the run's parent, who accepts this reading of the entry.

- **F2 — MEDIUM, class `scope`.** "Releases over every peer link, both ways" is built only for an own-user server, not a farm-user one.
  - Location: `internal/farmserve/serve.go`, where `followInstalled` starts only under `if opts.OwnUser != nil` (diff 004, lines 815–817). The same gap applies to `installedrelease.go`.
  - D9 asks that "a deploy on Neve reaches each machine linked to it, directly or through a peer that holds it".
  - On a farm-user serving machine, a deploy or a listener install never changes the farm user's server, `/var/lib/lymfarm/lym`. `tools/deploy` (`main.go`, `doc.go:18-20`) only moves hub listeners onto the new `lym`, and only the peer setup script reinstalls that server.
  - So in a deploy there, nothing carries the release to machines that only send runs to it. Those receivers get it only if the operator re-runs the peer setup script, or if their own pushes carry something newer.
  - `docs/gate-farm.md`'s new text claims more than this ("A machine passes on a release it installed: its listeners and its farm server restart as the new `lym`", diff 002 lines 90–91), with no own-user qualifier.
  - Fix: either have a farm-user server follow the machine's verified release too (for example, the peer setup script, or a watch the farm user can read), or narrow the doc's claim and defer the farm-user gap to the parent.

Tool calls:
1. `git show` of the base `glossary.md`, plus `git log -S`: the manifest showed `glossary.md` only at HEAD, and I needed to know whether the **peer** and **farm** lines predate the diff.
2. `grep` for "farm" in `tools/deploy`: the manifest did not cover whether a deploy updates the farm-user server, which F2 depends on.

No throwaway repositories created.
