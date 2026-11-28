---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/testkit/ghrec/scenarios_test.go#editPullRequest
    summary: "The scenario edits the real pull request even when its first Status read failed, then restores an empty title and body; the restore also runs on the same context and outside any cleanup, so a cancelled context or a killed run leaves the scenario text on the operator's pull request."
    fix: "In editPullRequest, stop after the first Status reading when its error is non-nil: return the readings so far and no Edit call, so the pull request is never edited without its own text in hand. Move the restore out of the scenario's step list into something that always runs: give scenario.run a restore hook, or have editPullRequest return a restore func, which TestRecordings_RealGitHub registers with t.Cleanup right after the first successful Status and runs under context.WithoutCancel(t.Context()) with its own timeout (an injected duration, not a package var). Keep the restore's result as the \"restore\" reading by recording it before the Cleanup returns, or make the Cleanup t.Errorf on failure naming the pull request and its original title, so an operator learns the text was not set back."
  - id: F2
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/testkit/ghrec/recordings_realgithub_test.go:70
    summary: "Compare mode diffs every reading whole, including the pull request's own title and body and GitHub's error texts, which PATTERN-test-stand-ins forbids (a contract test compares fields, never free text); a run against any other pull request, or after the operator edits the text, can never agree with the recording."
    fix: "Make editPullRequest also return the pull request's own title and body as bindings, for example {\"{pr-title}\": before.Title, \"{pr-body}\": before.Body} beside {head}, so the recording and compare mode hold them as placeholders; bind the same two placeholders to fixed values in TestRecordings_Replay. In compare mode, compare a projection of each reading: its Step, whether Err is empty, and its Value; never the Err text. Values shorter than minSubstringBinding stay literal, so for a title or body under six bytes TestRecordings_RealGitHub must t.Fatalf, naming the need for a longer title and body, or the projection must drop Title and Body from the comparison."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/testkit/ghrec/recordings_realgithub_test.go:61
    summary: "With -ghrec.write the test saves whatever the run produced, so a run whose steps failed, or whose restore failed, becomes the committed recording and the tier0 replay then pins that failure as expected."
    fix: "In TestRecordings_RealGitHub, before Save, check every reading in got: when any has a non-empty Err, t.Fatalf naming the step and its error and write no file. Keep this check in write mode only; a recorded failure a scenario means to capture would be a separate scenario that names the failure it expects."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/testkit/ghrec/record.go#Recording
    summary: "Bound values under six bytes (the pull request number, a short owner, repo or base such as main) are placeheld only as whole path segments, so they stay literal in error texts, readings, response bodies, and in the kept Link header, which Recording never placeholds at all; an error reading such as go-github's \"PATCH {api}repos/o/r/pulls/42: 422\" or pullrequest's \"#42\" then fails to replay under TestRecordings_Replay's number 7, and the package doc's claim that a recording holds each bound value as a placeholder is false."
    fix: "In Recorder.Recording, pass each kept header value through placeholdText and in NewReplay through bindText. For short values in texts, add a placeholding pass that replaces a short bound value only where it stands as a whole token of a URL or a #N reference: in Err and every reading Err, replace each request URL the recorder saw with its placeholdPath form (the recorder holds every exchange's path, so replace the literal path string before the substring pass), and replace \"#\"+number with \"#{number}\". Then correct the package doc paragraph on short values in ghrec.go to say where a short value is and is not replaced. Add rows to TestRecorderAndReplay_BindTheTestsOwnValues: a reading whose Err names the request URL and #7, recorded with {number}=7 and replayed with 12."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/testkit/ghrec/ghrec.go:422
    summary: "A recorded transport failure replays with a different text: the recorder keeps the bare transport error, while RoundTrip returns \"ghrec: recorded failure: <text>\", which http.Client wraps, so every reading that holds a recorded transport failure mismatches over the replay."
    fix: "In Replay.RoundTrip, return errors.New(answer.Err) for a recorded failure, with no ghrec prefix, so http.Client wraps it into the same text it wrapped over GitHub. Pin it in TestRecorderAndReplay_BindTheTestsOwnValues: make the roundTripFunc fail one request with a fixed error, assert the saved Exchange.Err, then assert that the replayed request's error text equals the error text the recording client saw, with the API root bound."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/testkit/ghrec/recordings_test.go#TestRecordings_Replay
    summary: "TestRecordings_Replay ranges over ghrec.Names(), which is empty while testdata holds only README.md, so it runs no subtest and passes; Replay.Client(), Names, Embedded, NewReading's error case and the scenario over a real pullrequest.Client have no failing row at any gate."
    fix: "Add a tier0 row in recordings_test.go that drives Replay.Client() with no GitHub recording: build a Recording literal through the Recorder in the opaque style TestRecorderAndReplay_BindTheTestsOwnValues already uses (a roundTripFunc answering fixed bytes), save it to t.TempDir(), and send one request through replay.Client() with client.NewRequest and client.Do, asserting the request reached the replay root and the answer decoded. Pin Names and Embedded by asserting Names() equals the set of testdata/*.json files (empty today) and that Embedded(\"no-such\") errors. Pin NewReading with a non-nil error as a literal reading row."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/testkit/ghrec/recordings_test.go#TestRecorderAndReplay_BindTheTestsOwnValues
    summary: "Behaviours the recorder and replay add have no row: keeping and replaying the Link header (go-github's paging reads it), setting recorded headers on a replayed response, Source.APIVersion from the request header, longestFirst for one bound value inside another, and asJSONString for a value whose JSON form differs from its text, which is the scenario body's newlines."
    fix: "Extend TestRecorderAndReplay_BindTheTestsOwnValues: have the roundTripFunc answer one request with a Link header naming page=2 and assert it in wantRec and on the replayed response's header; set X-GitHub-Api-Version on the recorded requests and expect it in wantRec.Source.APIVersion; add a binding whose value holds another bound value (for example {repo}=\"recorded-org-tools\" beside {owner}=\"recorded-org\") and a binding whose value holds a newline and a quote, each occurring in a recorded body and response, with the expected placeholdered and bound literals written out."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/testkit/ghrec/recordings_test.go#TestRecorderAndReplay_BindTheTestsOwnValues
    summary: "The change-order rule of Replay.answer is exercised with a single recorded change, so taking two changes in recorded order, a repeated identical change, and reads matched out of order between changes have no row; _lym/landing/summary.md claims the test pins change order."
    fix: "Record a second PATCH with another body after the first, plus a GET of another path between them, and assert that sending the second PATCH first is refused, that the two PATCHes are answered in recorded order, and that the GETs answer out of their recorded order within one window. Until then drop \"change order\" from the summary's description of the test."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/testkit/ghrec/ghrec.go:66
    summary: "keptHeaders drops Location and the X-Ratelimit-*/Retry-After headers that go-github reads to classify an answer, so a recorded redirect replays as a RedirectionError and a recorded rate-limit 403 as a plain ErrorResponse, answers GitHub never gave; its doc names only decoding and paging."
    fix: "Add Location, X-Ratelimit-Limit, X-Ratelimit-Remaining, X-Ratelimit-Used, X-Ratelimit-Reset, X-Ratelimit-Resource and Retry-After to keptHeaders, and change its doc to say it keeps the headers go-github reads to decode, page, follow and classify an answer. A Location value carries the API root and owner, so it goes through the header placeholding F4 adds."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/testkit/ghrec/ghrec.go#placeholdPath
    summary: "A short base branch with a slash (rel/1) is never placeheld, since go-github sends it unescaped as two segments; and when owner equals repo (octocat/octocat) both segments become {owner} because longestFirst ties by name, so either recording misses every request replayed under distinct values."
    fix: "In placeholdPath, match a bound value against runs of consecutive segments joined by \"/\" as well as single segments, so rel/1 becomes {base}. For equal values, placehold owner and repo by position in a /repos/<owner>/<repo>/ path: when the path opens with repos, map segment 2 to {owner} and segment 3 to {repo} whenever they equal those bindings, before the general pass."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/testkit/ghrec/record.go#RoundTrip
    summary: "Recorder keeps both exchanges of githubclient's 401-then-retry with a fresh token, but the replay client has no auth retry and takes the 401; and a failed read of an answer body returns an error without keeping the exchange, so the replay refuses a request the client saw fail."
    fix: "In Recorder.RoundTrip, keep a 401 answer only when it is the final answer the caller sees: buffer the 401 exchange and drop it when the next exchange is the same method, path, query and body; alternatively have TestRecordings_RealGitHub Fatalf when the recording holds a 401 followed by a retry. On a body read error, keep the exchange with Err set to the read error's text before returning it."
---

### [BLOCKING] The real pull request's title and body are not reliably restored

**Location:** `internal/testkit/ghrec/scenarios_test.go#editPullRequest`

**Issue:** `Status` returns `Status{}` on any failure, including a failed reviews page after the pull request itself was read (`internal/pullrequest/client.go`, `Status`).
`editPullRequest` still sets the scenario text, then "restores" `before.Title` and `before.Body`, both empty, so the operator's pull request loses its text or keeps the scenario's.
The restore is a plain step on the scenario's context, so a test timeout or a killed process skips it.
The decision record calls editing a real pull request an outward-facing act, which makes leaving it damaged the worst failure this kit can have.

### [BLOCKING] Compare mode compares free text

**Location:** `internal/testkit/ghrec/recordings_realgithub_test.go:70`

**Issue:** `cmp.Diff(want.Readings, rec.Readings)` compares every reading whole.
The `status` reading holds the pull request's own title and body, which no placeholder covers, and every error reading holds GitHub's text.
`PATTERN-test-stand-ins` says the contract test compares "the fields, the event kinds and how a screen is classified, never free text".
In practice compare mode agrees only with the very pull request the recording was made on, while its text is unchanged, though the flags let the operator name any pull request.

### [MEDIUM] Write mode saves a failed or partial run

**Location:** `internal/testkit/ghrec/recordings_realgithub_test.go:61`

**Issue:** The write branch calls `Save` without looking at the readings, so a run where a step or the restore failed is written as the recording, and the tier0 replay then holds that failure as the expected behaviour.

### [MEDIUM] Short bound values and the Link header stay literal in a recording

**Location:** `internal/testkit/ghrec/record.go#Recording`

**Issue:** `placehold` skips values under six bytes and `placeholdPath` only touches paths, so the number, a short owner, repo or base, and the raw `Link` header (never passed through placeholding) keep the real values.
go-github's error text names the full request URL and pullrequest's wraps name `#<number>`, so any error reading fails over a replay bound to other values.
The package doc says "A recording holds each value a test binds as a placeholder", which these cases contradict.
The `Link` header also carries the real repository's URLs into a committed file.

### [MEDIUM] A recorded transport failure replays with another text

**Location:** `internal/testkit/ghrec/ghrec.go:422`

**Issue:** The recorder stores `err.Error()` of the transport failure, and the client's reading holds `http.Client`'s wrap of it.
The replay returns the text with a `ghrec: recorded failure: ` prefix, which `http.Client` wraps again, so the reading differs from the recorded one.
No test exercises this path.

### [MEDIUM] The tier0 replay test runs nothing today

**Location:** `internal/testkit/ghrec/recordings_test.go#TestRecordings_Replay`

**Issue:** With only `testdata/README.md` embedded, `ghrec.Names()` is empty and the test passes with no subtest.
`Replay.Client()`, `Names`, `Embedded`, `NewReading`'s error case and any go-github decoding over the replay have no failing row.
The summary describes the test truthfully but says nothing about it being vacuous until a recording lands.

### [MEDIUM] Recorder and replay behaviours without a row

**Location:** `internal/testkit/ghrec/recordings_test.go#TestRecorderAndReplay_BindTheTestsOwnValues`

**Issue:** The opaque test pins the headline rules but not header keeping and replay, `Source.APIVersion`, nested bound values, or JSON-escaped values such as the scenario body's newlines.
Each is a behaviour the diff adds, so each needs a row.

### [LOW] Change order is pinned with one change

**Location:** `internal/testkit/ghrec/recordings_test.go#TestRecorderAndReplay_BindTheTestsOwnValues`

**Issue:** The recording holds a single PATCH, so ordering among changes and out-of-order reads are untested, though the summary lists "change order" among what the test pins.

### [LOW] Headers go-github classifies by are dropped

**Location:** `internal/testkit/ghrec/ghrec.go:66`

**Issue:** Without `Location` or the rate-limit headers, a replay turns a recorded redirect or rate-limit answer into a different go-github error.

### [LOW] Path placeholding misses a short slashed base and owner equal to repo

**Location:** `internal/testkit/ghrec/ghrec.go#placeholdPath`

**Issue:** `rel/1` spans two segments and is under six bytes, so it is never replaced.
For `octocat/octocat` both segments become `{owner}`, and the tie-break by name decides it.

### [LOW] Recorder edge paths keep what the replay cannot answer the same way

**Location:** `internal/testkit/ghrec/record.go#RoundTrip`

**Issue:** githubclient's 401 retry leaves a 401 exchange the unauthenticated replay client takes first.
A failed answer-body read is returned without being kept.

## Checked and not a defect

- Scope: the kit, the tier0 tests, the tier3 contract test with `-ghrec.write`, the mail test left on `prkit`, and the change description's recording step all match the record's added entry.
  The summary cannot name a repository, since the entry says no run has the operator's word for one; it states what the pull request must be and gives the command.
- The recording command: `lym gate test` passes the arguments after `--` into tier3's `{args}` (`internal/gatecli/cli.go`, the hub's tier3 command `go test -json {targets} {args}`), and `go test` runs the binary in the package directory, so `-ghrec.write testdata` writes into the embedded directory.
  `recordCommand` matches the summary's command with `<dir>` in place of `testdata`.
- No token reaches a recording: the recorder sits below githubclient's `authRT`, keeps no request header, and keeps only `Content-Type` and `Link` of the answers.
- Repository rules: tiers, `TestMain` under `tmuxkit.Main`, testkit import limits, file headers and the pull-request guards all hold; the `docs/overview.md` line and the `internal/pullrequest/doc.go` sentence are true of the tree.
- Merge danger: the diff changes no record format, setting or data and pushes nothing when merged; `two-way` with blast radius `testkit` holds.

## Focus departures

- "Check that the command given, and the one in recordCommand, actually runs and writes into the embedded testdata directory."
  I did not run it: the directive itself and the decision record forbid running the tier3 test or calling a real repository.
  I settled it by reading the gate verb's argument handling, the hub's tier3 command and the test's flags instead.
