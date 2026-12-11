---
round: 2
focus:
  - "In internal/creelengine/server.go `daemon.resolve`, check whether a sender that is not KindStrand and not judged tented (for example a program-claim sender whose reed.json entry was removed) still gets the placement check when tenting is on, and whether tenting_test.go tests that path through resolve, not only through checkTentedPlacement directly."
  - "In internal/creelengine/identity.go, check that the way-forward text of the no-record refusal in checkTentedPlacement names a step that really writes the strand's identity record, given that reedengine's StrandIdentity doc says the record is written only at the strand's add."
  - "Check that internal/creelengine/doc.go and the change description in _lym/landing/summary.md state which verbs the placement refusal covers, given that resolve serves every verb except deliver, confirm and the broker's."
---
