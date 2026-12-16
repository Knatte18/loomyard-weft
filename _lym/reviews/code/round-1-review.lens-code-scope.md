```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the goal points of the decision record, which has a Goal section only and no Added after Discussion entries.

**Decisions (goal points)**
- **G1:** Judge a sender's tenting by what its own launch records, not by the hub's tenting switch. This is meant to stop the unconfined orch of a tenting hub from counting as tented.
- **G2:** Name a way forward that works, in place of the request to relaunch a receiving orch under tenter, which no orch start allows.
- There are no Added after Discussion entries.

**Per change**
- **C1:** `senderTented` drops the `HubTenting` branch for strand senders, so they share the pane and launch-record path (`internal/creelengine/tenting.go:80-106`). Traces to G1.
- **C2:** `placementChecked` still checks untented strand senders against the identity records while tenting is on or cannot be read (`internal/creelengine/server.go:319-333`). Forced by C1. Before C1, a strand of a tenting hub counted as tented and was checked for that reason. Without C2, C1 would drop that check and open the rename-own-strand route.
- **C3:** Adds `tentedReceiverWayForward` and wires it into the returned-mail notice across hubs (`internal/creelengine/outbound.go:160-167`) and the drop across machines (`internal/creelengine/machineinbound.go:55-56,146-147`). Traces to G2.
- **C4:** `refuseTentedInject` loses `isText`, so a refused command inject into an orch of the same hub names a post, not a relaunch under tenter. Covers `internal/creelengine/tenting.go:180-194` and the `internal/creelengine/verbs.go:1059` caller. Traces to G2. Before, that refusal offered the same relaunch under tenter that no orch start allows, which is the goal's defect.
- **C5:** The `internal/creelengine/doc.go` package doc, the `HubTenting` comment in the `Tenting` interface, and `pattern/PATTERN-agent-addressing.md`'s rule text. Forced by C1–C4, since each stated the old sender rule or way forward.
- **C6:** `internal/creelengine/tenting_test.go`, including the changed rows, the new rows and the cross-hub table rewrite. Commit d7a66049 is part of this; it places the test process's pane in the receiving hub's identity records. Forced by C1–C4: the old rows set the sender's tenting through `hubOn`, and the new behaviour needs its regression rows.
- **C7:** The `docs/research/area-trial-lyt-steps-4-7.md` preamble outcome and its `docs/research/README.md` index entry. Forced by C1 and C3 under `PATTERN-research-preamble`, because the change acts on that study's findings.

**Per decision**
- **G1:** built by C1, with C2, C5, C6 and C7 forced by it.
- **G2:** built by C3 and C4, with C5, C6 and C7 forced by them.

**Findings:** none. Every change traces to G1 or G2 or is forced by a change that does, and each goal point is built by at least one change.

Tool calls: none; the inherited context held everything this lens needed.
