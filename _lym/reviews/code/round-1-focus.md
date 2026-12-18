---
round: 1
focus:
  - "Refusal and way-forward text against D2 and D4: compare peerLinkStep in internal/creelcli/slackbridge.go and peerLinkWayForward in internal/creelengine/machinemail.go, state by state (no meeting, other side not approving, not linked, linked without mail, unreadable record). Do the two agree with each other and with the record, and does each named verb, field value and tent restriction match what internal/peercli actually does?"
  - "Which name keys the gate: does the machine handed to SendReady (the address's machine for a post, original.SendingMachine for a reply) share a namespace with Meeting.Machine and the approved peer's name, including renamed machines and former names? Do the send gate and the relay handover in internal/slackengine/bridgeout.go then agree for every such case?"
  - "Gate order in slackBridge.SendReady: does the link route read or require anything of Slack beyond what D1 allows, and does every error path, on both the link and the Slack route, end in the refusal and way forward D1 and D2 ask for?"
  - "The two follow-up commits shortening the post verb's help in internal/creelcli/cli.go: was any statement of behaviour lost or changed by the rewrite (for example about --expect-reply or --reply), is it still stated wherever a caller would look, and is the edit within the scope the record gives this help text?"
  - "D5 sweep: search the repository (docs, help texts, comments, stencils, PATTERN files) for wording that still ties mail across machines to Slack, the slack button or 'the Slack bridge' after D1, including places the record's list does not name."
  - "The new test rows against the acceptance criteria: is every listed meeting state asserted, does each assertion tell the intended refusal apart from any other, and does the TestCreelCLI row, which builds its bridge with newSlackBridge, stay independent of the running user's own Slack, peer and config directories?"
  - "The new CarriesMail method in lymnet/peerservice/meeting.go and lym peer list's linked, mail and meetings_error output in internal/peercli/list.go: do they satisfy PATTERN-network-module and any rule the repository has for changing lymnet, and does the list output keep D4's check readable when the meeting record does not read?"
---

Seed focus for round 1, drawn from the decision record and a reading of the committed diff. The entries are places to look, not findings.
