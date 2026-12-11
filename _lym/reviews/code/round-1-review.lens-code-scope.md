```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the decision record.

**Decisions** (the record has only a Goal, with no `Added after Discussion` entries):
- G1: The daemon checks each post's claimed sender against the peer it reads (SO_PEERCRED, pidfd, the strand identity record) and refuses a mismatch.
- G2: A test posts from a tented session under another strand's name and expects the refusal.

**Per change:**
- C1, `internal/creelengine/identity.go`: adds `PlacedPane` and `checkTentedPlacement`. Traces to G1.
  - It also moves the ancestry walk into `firstAncestor`. That move is forced by C1, since `paneOfPeer` and the new check share the walk.
- C2, `internal/creelengine/server.go` (`resolve`): runs `PlacedPanes` and `checkTentedPlacement` for a tented sender, and refuses when the records cannot be read. Traces to G1, with two departures from its wording:
  - It runs for every verb that goes through `resolve`, not only posts. Finding S1 below.
  - It checks tented senders only, where G1 says "each post". The narrowing follows the goal's own framing: "only creel's daemon can" stop a tented session. An untented session can write the identity records itself, so the check would guard nothing there. No finding.
- C3, the `PlacedPanes` method on the `Tenting` seam plus `hubTenting.PlacedPanes` and `placedPanes` in `internal/creelcli/tenting.go`: these supply the strand identity records G1 names. Traces to G1.
- C4, `doc.go` in both packages and the file headers of `identity.go`, `tenting.go` and `tenting_test.go`: forced by C1–C3.
- C5a, the `GuardsTheGoal_ATentedSessionPostingUnderAnotherStrandsNameIsRefused` row in `internal/creelengine/tenting_test.go`: traces to G2.
  - Tentedness comes from the fake's `hubOn`, and the other strand's name comes from reed's state giving the pane to orch while the records give it to alpha. That is the goal's scenario at the seam.
- C5b, the `TentedPeerIsPlacedByTheIdentityRecords` table in `identity_test.go`, the records-unreadable row, and `TestPlacedPanes_PairsARecordWithTheLivePaneOfItsIDAndPID`: tests forced by C1–C3.
- C5c, the restructure of `TestDaemon_TentedSenderMail`:
  - `wantRefused` becomes `wantErr`.
  - The journal is read through `OpenStore` after `daemon.stop()`, instead of the client's `VerbLog`.
  - Each row's pane is placed by `placedAs(tt.pane)`.
  - The cross-hub test's fake gets `placed: placedAs(alpha)`.
  - All of this is forced by C2: a refused sender is now refused `VerbLog` too, and every existing tented row needs a matching record.

**Per decision:**
- G1: C1, C2 and C3, with C4 forced.
- G2: C5a.

**Findings:**

- S1. Severity LOW, class `scope`. Location: `internal/creelengine/server.go:331-339`.
  - The placement refusal sits in `resolve`, which every non-broker verb other than deliver and confirm goes through. A tented sender that fails placement is refused log reads and the other verbs too, not only posts.
  - G1 names posts only. This widening is not stated in the commit message or carried by a `Pattern-Departure:` trailer, though the summary's Tests section mentions it in passing.
  - Evidence:
    - `server.go:298-303`: `serve` calls `d.resolve` for all those verbs.
    - `tenting_test.go:285`: "A sender refused at placement is refused every verb".
    - The decision record, Goal, Idea line.

No other findings: every change traces to G1 or G2 or is forced by one, and both goal points are built.

Tool calls: none. I created no throwaway repository.
