# Test viewcli's A5 pull-request read end to end

`hub-view-now-followup-802cd0` · Task · enhancement, landing

Depends on: [`hub-view-now`](design-hub-view-now.md)

No test runs internal/viewcli/runs.go readPullRequest. Its PR-Review gate, its AwaitsWord filter and its record paths are untested, because pullrequest.WriteRecord is the record's only writer and PATTERN-github-auth bars viewcli, tests included, from importing internal/pullrequest. Closing the gap first needs a decision on the pattern: either a test-support writer of the run's pull-request record that a view test may reach, or a landingshed export of one. A test can then seed a run at PR-Review in TestListHubs and assert its A5 line on the inbox panel.

The arbiter of run hub-view-now left this work outside the run when it ruled finding F6 of round 1 at Code-Bouncer: Accept the split coverage (a): landingshed's TestReadPullRequestFacts over records pullrequest.WriteRecord writes, plus hubview's TestInboxPanel rendering the A5 item, together meet D11's A5 criterion; no viewcli test seeds a pull-request record, since PATTERN-github-auth bars a writer serving viewcli.
