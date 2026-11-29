---
round: 2
focus:
  - "internal/testkit/ghrec/scenarios_test.go, editPullRequest, and its caller in recordings_realgithub_test.go: does every path (a failed first Status read, including a failed reviews page after the pull request was read; a failed step; a cancelled context or test timeout) leave the real pull request's title and body as they were, and does the operator learn of a restore that failed?"
  - "internal/testkit/ghrec/recordings_realgithub_test.go, compare mode: which parts of a reading are compared, can the run agree with a recording made on another pull request or after its text was edited, and does the comparison hold to PATTERN-test-stand-ins on free text while still failing on a real change of GitHub's answers?"
  - "internal/testkit/ghrec/recordings_realgithub_test.go, write mode: can a run with a failed step or a failed restore still write a recording file?"
  - "internal/testkit/ghrec, record.go and ghrec.go placeholding: with bound values shorter than six bytes, a base branch holding a slash, and owner equal to repo, do error texts, reading errors, response bodies, request paths and kept headers replay under other bound values, does any real repository URL reach a committed file, and is the package doc's statement about placeholders true of the code?"
  - "internal/testkit/ghrec, Recorder.RoundTrip and Replay.RoundTrip: does a replay give the client the same outcome the recording client saw for a transport failure, a failed answer-body read, a 401 followed by githubclient's retry, a redirect and a rate-limit answer?"
  - "internal/testkit/ghrec/recordings_test.go: while testdata holds no recording, which added behaviours (replay client, Names, Embedded, NewReading with an error, header keeping and replay, API version, nested and JSON-escaped bound values, ordering among several changes) have a row that would fail if they broke, and are any new expected values computed the way the code computes them?"
  - "_lym/landing/summary.md: does each claim about what the tests pin match the tests as the diff leaves them?"
---
