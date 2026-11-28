---
round: 1
focus:
  - "internal/testkit/ghrec/scenarios_test.go editPullRequest, with recordings_realgithub_test.go: trace each step's failure path (a failed Status or Edit, a cancelled context, a Fatalf). Settle what text reaches the real pull request, whether its own title and body are always restored, and whether -ghrec.write can save a recording of a failed or partial run."
  - "internal/testkit/ghrec/record.go Recording and ghrec.go NewReplay: list every recorded field, including kept headers such as Link, error texts and response bodies. Settle which are placeholdered and bound, and what a committed recording could still carry from the real repository, account or credentials."
  - "ghrec.go placehold, placeholdPath, mapQuery and bind: settle whether a recording made with real values replays under other values. Cover values shorter than six bytes (owner, repo, base, number) in queries, bodies, responses and readings; a base branch containing a slash; escaped forms; one bound value inside another or inside a placeholder; and the order of replacement."
  - "internal/pullrequest calls driven by the scenario, against what the replay can answer: settle whether every request shape the client sends (REST, GraphQL, pagination, redirects, rate-limit headers go-github reads) matches and decodes over Replay, and whether the replay can answer something GitHub never answered to that request."
  - "ghrec.go answer and Remaining: check the read-repetition and change-ordering rules against the package doc and doc comments, for reads recorded between changes, repeated changes and refused requests."
  - "recordings_realgithub_test.go compare mode: settle whether readings from a later run, or from another pull request or repository, can agree with a recording, given the values the readings carry that no placeholder covers."
  - "TestRecordings_Replay with no recording stored: settle what it checks today, whether the diff's behaviour (scenario, Embedded, Names, Client, GraphQL or error paths) has coverage, and whether the commit messages and _lym/landing/summary.md claim more than runs."
  - "Scope against the decision record's added entry: check each thing it asks for against the diff and the change description, including the recording step naming repository, pull request and tier-3 command. Check that the command given, and the one in recordCommand, actually runs and writes into the embedded testdata directory."
  - "Repository rules for a new testkit package: read the constraints document and the stand-in and test-tier rules it names, compare with internal/testkit/tmuxrec, and settle whether ghrec's tiers, TestMain, imports, file headers and docs comply, and whether each changed doc sentence (docs/overview.md, internal/pullrequest/doc.go) is true of the tree."
  - "_lym/landing/summary.md: check each claim against the diff, and its Merge danger door and blast radius against what the diff can break or push outward."
---

The answer key is the decision record alone; its one `Added after Discussion` entry narrows the board entry,
so leaving `internal/loomcli/prreview_mail_integration_test.go` on `prkit.API` is licensed.
The review must not run the tier-3 test or call a real repository.

The directive's "Artifacts under review" section calls the decision record a list of artifact paths,
but the file holds the record itself.
The subject is the committed diff, as the rubric says.
