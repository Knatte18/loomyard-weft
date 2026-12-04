```yaml
lens: fix-affected-set
outcome: reported
```

Task: lens fix-affected-set, checking that the F1 fix covers every site that names the apt-get recordings directory.

Unchecked findings: none (F1 is the only finding, and I reran its search).

no findings

The search found one remaining declaration of the directory, `aptRecordingsDir` in `internal/testkit/farmkit/apt.go:17`. This covers the `farmserve` constant the review named and also the third copy in `provision_test.go` (`aptRecordings`), which it did not name. No other hit declares or joins the path (`docs/research` was excluded from the search).

Outside the rubric's scope: the dpkg recording path is also declared twice (`dpkgRecording` in `provision_test.go` and `dpkgStatusRecording` in `apt_integration_linux_test.go`), which the fix did not touch.

Tool calls:
- `git grep` over the tracked tree for `testdata…apt-get`, `"testdata", "apt`, `aptRecordings` and recorded-answer names: my context only held a search taken before the fix, limited to `*.go` and `*.md`.
