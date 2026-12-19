---
round: 1
focus:
  - "D6 and D8 rule map against the diff: for every deleted top-level test, subtest, table case and assertion, does the map name it, and does the named row or flow assert the same rule? Include cases cut inside kept tests (TestCLI, TestCreelCLI, TestStore_Mail, TestScheduler_*, TestInboundRead, TestBridgeReceive, TestOutboundRead) and the creelengine and slackengine test files whose lines shrank or moved into rig_test.go."
  - "Loosened checks: where a flow, rig or kept subtest replaced narrow tests (TestSyncFlow, TestConcurrentWriterFlow, TestPushReplayFlow, TestOriginReconcileFlow, TestIntakeFlow, the verb-family tables, the edited TestBridgeReceive and TestInboundRead subtests), was an assertion, refusal text or way forward, side-effect check or failure case weakened or dropped, and is each one declared?"
  - "Moved production rules (holdwrite.go, sync.go, runsettings.go, intake.go, tenting.go, deliver.go, verbs.go and mailrules.go, inbound.go, outbound.go, bridgein.go, bridgeout.go, relay.go): does each keep D2's behaviour, with the same refusal words, the same read order and no new read, the same precedence between refusals, and the same lock held around the judgement?"
  - "Do the new rule tables take expected values from literals, assert words and way forward on every refusal row, and cover the branches D3 names, including the two skip-variable rows placed as D3 says with serial t.Setenv subtests?"
  - "D5 shared hub and daemon in TestCreelCLI: does each step on it meet every one of D5's conditions, with the Setenv and pair-slug use free of order coupling, and is each other step placed as D5 lists it?"
  - "D4: one rig file per package in the right test package, the named per-file builders gone, the named smoke builders unchanged, no hub or repository builder or fixture wrapper in a rig, and no new stand-in or new stand-in answer content."
  - "D7 and D8 figures: does each builder cap equal the count the change leaves, do the stated after figures describe the final tip, and what does the diff and the commit text say about boardengine tier1 git calls rising, and test lines rising in creelengine and slackengine, against the goal and PATTERN-test-speed's baseline rule?"
  - "D9 and names: do the PATTERN holder lines, the testonlycode allowlist entry for judgeHoldWrite, the file-length ratchet, and test comments or doc.go lines that name a test or file all match what exists after the change, including renamed files and their build tags and tier calls?"
---

Seed for round 1. The diff is test-heavy, so the main risk is a rule that lost its only holder or a check that got weaker without being declared. The production moves are the second risk.
