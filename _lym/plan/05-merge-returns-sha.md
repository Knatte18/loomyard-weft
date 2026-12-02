# Card 5 — merge-returns-sha

**Edit:**
- `internal/pullrequest#API`
- `internal/pullrequest#Client.Merge` -> `func (c *Client) Merge(ctx context.Context, number int, expectedHead string, squash bool, title, message string) (string, error)`
- `internal/testkit/prkit#Answer`
- `internal/testkit/prkit#API.Merge` -> `func (a *API) Merge(_ context.Context, number int, expectedHead string, squash bool, title, message string) (string, error)`
- `internal/landingshed#scriptedCall`
- `internal/landingshed#fakePullRequestAPI.Merge` -> `func (f *fakePullRequestAPI) Merge(_ context.Context, number int, expectedHead string, squash bool, title, message string) (string, error)`
- `internal/pairteardown#closeRecordingAPI.Merge` -> `func (a *closeRecordingAPI) Merge(context.Context, int, string, bool, string, string) (string, error)`
- `internal/landingshed#Finalize.mergeOnGitHub`
- `internal/pullrequest_test#TestClient_Calls`

**Uses:**
- `internal/pullrequest/doc.go`
- `internal/testkit/prkit/doc.go`
- `internal/landingshed/doc.go`

**Intent:** D5's GitHub merge commit: `pullrequest.Client.Merge` returns the merge commit SHA GitHub's merge answer carries, so Finalize can record it.

- The `pullrequest.API` interface method `Merge` returns `(string, error)`; the interface takes no arrow.
- `Client.Merge` keeps the `*github.PullRequestMergeResult` it discards today and returns `result.GetSHA()` on success, "" with every error.
- `prkit.Answer` gains `MergeSHA string`, which `API.Merge` returns beside `Err`, so an integration test scripts the commit GitHub reports.
- `scriptedCall` gains a `sha string` field that `fakePullRequestAPI.Merge` returns.
- `closeRecordingAPI.Merge` keeps panicking under the new signature.
- `Finalize.mergeOnGitHub`, the one production caller, takes `_, err :=` on this card and changes nothing else; card 7 records the SHA.
- `TestClient_Calls`' `Merge` subtest asserts the successful merge returns "m", the SHA its server already answers, and "" with each refusal. Adds under 0.05 s to a tier0 run.

**ImpactSummary:** One interface method re-signed with its four implementers and one production caller; only `TestClient_Calls` asserts the new result, and the scripted fakes default the SHA to "".

**Commit:** 5: Return the merge commit SHA from the pull request merge
