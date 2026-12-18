---
round: 2
focus:
  - "`lymnet/peerservice` now takes `peerservice.MachineMail` from its host, beside `farmjob.Jobs` and `peerservice.HubFacts`. Do the Rule line in `pattern/PATTERN-network-module.md`, its entry in `PATTERN.md` and the list of what crosses into the module agree with the code, and is any change to the rule one the run's directive declares?"
  - "`netkit.StandInMachineMail` stands in for `creelcli.PeerMail` in the peer service's tests. Does a contract test in `cmd/lym/machinemail_integration_test.go` hold every method the tests rely on (Outbound, Deliver, Settle) to the real carrier, and do the sentences in `pattern/PATTERN-test-stand-ins.md` and `pattern/PATTERN-network-module.md` claim no more and no less than that test covers?"
  - "In `internal/creelcli/peermail.go`, for each failure of `Deliver` and `Settle`: is it answered as a final refusal or as no answer, and does the sender then get a truthful outcome and way forward (`machineHoldWayForward` in `internal/creelengine/machinemail.go`), with a real settle failure still logged?"
  - "In `lymnet/peerservice/mail.go` and `link.go`, `takeLetter` and `takeAnswer` call the host on the link's reader. Can a slow or unanswering host end the link by rate or hold up other links, and does a failed or blocked mail send in the writer harm offers and release pushes?"
  - "When the link and the relay both carry one message, or a meeting record is rewritten while a held link stays open (`lymnet/peerservice/link.go`, `internal/creelengine/machinemail.go`), can the sender get contradicting notices or a wrong carrier be chosen?"
---

The entries cover the areas where the change meets the repository's rules and where its failure paths decide what a sender is told.
