```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what each change in the diff forces outside the lines it touches.

**Per-change set**

- **New package `internal/testkit/ghrec`** (exports `Recording`, `Exchange`, `Reading`, `Source`, `Bindings`, `Recorder`, `Replay`, `NewReplay`, `NewRecorder`, `NewReading`, `Load`, `Save`, `Path`, `Embedded`, `Names`).
  - Callers outside the package: none. The decision record's added entry keeps `internal/loomcli/prreview_mail_integration_test.go` on `prkit`, so that test is outside the set and correctly untouched. Covered.
  - The "Testkit" import rules: the non-test files import only the stdlib and go-github. `os/exec`, gitexec, gitkit, hubforge, tmuxkit and llmkit appear only in test files (`testmain_test.go` imports `tmuxkit`), which the rules allow. Covered.
  - `cmd/lym/hermeticenv_test.go` allowlist: it lists `internal/testkit/tmuxrec/` because that kit spawns tmux. ghrec spawns no process, so it needs no entry. Covered.
  - `cmd/lym/ghguard_test.go` pull-request and import guards: no non-test ghrec file imports `internal/pullrequest` or calls a go-github mutation. The `Edit` calls go through the client in test files, which the guard does not scan. Covered.
  - `docs/research/no-fake-other-modules.md`: line 56 says `prkit` `goes` once callers drive the real client over recorded GitHub answers, and the sweep's step 2 calls for building one stand-in per outside boundary. The diff starts step 2 for GitHub, and the `goes` verdict stays true while `prkit` remains. No edit is forced. Covered.
  - `PATTERN.md` and `pattern/PATTERN-test-stand-ins.md`: both describe the stand-in rules generically and name no kit. No edit is forced. Covered.
  - `docs/overview.md` testkit list: the diff adds a ghrec line beside the tmuxrec line. Covered.
- **`internal/pullrequest/doc.go`**: the sentence changes from "httptest server" to "a stand-in for GitHub's API".
  - Readers: the package's own `client_test.go` still points `NewWithClient` at httptest servers. An httptest server is a stand-in for GitHub's API, so the new wording stays true. Covered.
  - Sibling doc: the `NewWithBaseURL` doc in `internal/githubclient/githubclient.go:31` still says "Tests use this to target httptest servers". The recorder now also calls it, with an empty base URL, but httptest remains one true use, so the sentence is not wrong. No edit is forced. Covered.
- **`docs/overview.md`**: one added sentence. It is true of the tree, since `Replay.Client()` returns the go-github client a test hands `NewWithClient`. Covered.
- **Commit messages and departures**: neither commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. None is needed: the diff loosens no existing test and fixes no bug, and the record asks for none. Covered.
- **Declared PATTERN changes**: the directive declares none, so there is nothing to check. Stencil wording: the diff changes no stencil.

**Findings**

None. Every member of the affected set is covered by the diff or still holds unchanged.

**Tool calls**

1. Grepped `docs/research/no-fake-other-modules.md` for its prkit and GitHub rows, and searched the tree for tmuxrec mentions, to find the docs, guards and allowlists that list recorded-stand-in kits. The manifest did not cover them.
2. Read the inventory doc's sweep order, the tmuxrec mentions in `PATTERN.md`, `pattern/` and `docs`, and the httptest mentions in the githubclient and pullrequest doc files, to see whether any of them now needed an edit.
3. Grepped `internal/testkit/enforcement_test.go`, `cmd/lym` and `gateslot` for per-kit lists (tmuxrec entries), to see whether a new kit needs an allowlist entry.
