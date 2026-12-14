---
round: 2
focus:
  - "internal/viewcli/hubs_test.go, seedHaltedRun and whatever seeds the halted run now: are batten's and the child's run status records and HaltFacts produced by shed's own writers, as PATTERN-test-stand-ins asks, and do the halted-run assertions of TestListHubs still run somewhere?"
  - "internal/viewcli/runs.go readRuns and internal/hubview/inbox.go InboxItems: can a run that is done or cancelled, including one cancelled at PR-Review with its pair kept or with a driver-dead key in its notice marker, still give an inbox item or raise OperatorCount, and does a test cover it?"
  - "internal/hubview/inbox.go haltKind and internal/stopclass/stopclass.go Settle: what do the hubs and inbox panels do with a halt class outside the settlement table, with an empty class at halt 0, and with a recorded class?"
  - "internal/viewcli/runs.go readHalt: do the class, halts-at-row, stuck cause and since shown for a halt belong to the current stop, including a precondition-unmet halt that appends no history entry?"
  - "Filter links in internal/hubview/gateruns.go gateFilters, internal/hubview/inbox.go Render and internal/hubview/hubspanel.go Render: does choosing or clearing one filter keep the page's other filters, as D6's status and hub filter in the URL needs, and does a test assert it?"
  - "internal/hubview/gateruns.go readFarmQueue: which test drives the live listener branch (the Held check, the host from Farms[0].Machine, the holder and queued conversion, ExpectedSeconds) that D6's acceptance criterion names?"
  - "internal/viewcli/runs.go readPullRequest: what covers its PR-Review gate and record paths against D11's acceptance criterion for the A5 item, given that PATTERN-github-auth bars viewcli, tests included, from importing internal/pullrequest?"
  - "internal/viewcli/runs.go session reads against the A6 spec of any session in state asking: are asking sessions under the hub's prime listed, and does _lym/landing/summary.md agree with the code?"
  - "Time displays: internal/hubview/inbox.go for an open ask past its deadline, internal/hubview/gateruns.go runProgress and waitProgress for a farm time ahead of this machine's clock, and internal/dobbyengine/runnotice.go LiveNotices with docs/hub-view.md for what a notice's age means."
  - "internal/hubview/templates/hubs.html at two rows against D5's one line per hub with its counts, and internal/dobbyengine/doc.go for whether the package doc still states that its caller tells it every path it touches, within the 1000-line cap."
---

Each entry names a place and a question for a fresh reviewer to settle from the diff.
