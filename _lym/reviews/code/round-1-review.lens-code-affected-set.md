```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches, and whether each member of that set was updated.

Per change, the set found:

1. **The new recording `internal/testkit/ghrec/testdata/pull-request-edit.json`.**
   - Read by `TestRecordings_Replay` (`recordings_test.go`), through `ghrec.Names` and `Embedded`, against the `scenarios` map (`scenarios_test.go`, name `pull-request-edit`). Its name matches a scenario: covered.
   - `TestNamesAndEmbedded_HoldTheTestdataRecordings` globs `testdata/*.json`, so the new file is picked up: covered.
   - `TestRecordings_RealGitHub` (`recordings_realgithub_test.go`) compares its readings with `Embedded(name)`. The recording's steps (`requires-pull-request`, `status`, `edit`, `status-after-edit`, `restore`) match the step names in `editPullRequest`: covered.
   - Package doc `ghrec.go:28-33` ("Recordings live in this package's testdata directory…", "The package's tier0 test replays every recording") is now true. Nothing in it says no recording exists: covered.
   - `testdata/README.md` says files are written by the tier3 test with `-ghrec.write`. The `source.command` in the recording matches `recordCommand`: covered.
   - `pattern/PATTERN-test-stand-ins.md` "Something outside the repository" asks for a source line (the command, date and `api_version` are present), a tier0 replay and a tier3 contract test. All three exist: covered.
   - `docs/overview.md:2131` describes ghrec in a way that is still accurate and makes no claim of "no recording": covered.
2. **The mail test moved from `prkit.API` onto `ghrec.Replay` (`internal/loomcli/prreview_mail_integration_test.go`).**
   - `docs/research/no-fake-other-modules/loom-landing.md:187` (the `prkit` row) is updated by the diff to say "Done for" the mail test: covered.
   - `loom-landing.md:33` and `:103` name the mail test for its creel delivery and `MailAgent` seams, not GitHub. They are unaffected and still accurate.
   - `docs/research/no-fake-other-modules.md:56` keeps the `prkit` verdict `goes`. That is still accurate, since other `prkit` callers remain (`beamcli` `pr_test.go`, `land_test.go`, `describe_test.go`; `loomcli` `finalize_queue_integration_test.go`, `landlocally_integration_test.go`; `pullrequest/mergestate_test.go`). No change is forced.
   - The inventory's sweep list (`no-fake-other-modules.md:70`) is a plan with no status claim. No change is forced.
   - The test's own file header gains a line on the ghrec recording. `prReviewMailDeps`'s doc comment is updated to describe the recorded GitHub state: covered.
   - Nothing else imports or asserts the removed `prkit` usage in this file.
3. **The new tests in `internal/testkit/ghrec/recordings_test.go`.** They have no external readers. They use the existing package helpers `send` and `roundTripFunc`, unchanged. No doc or fixture describes them: covered.
4. **The `loom-landing.md` row change.** It agrees with the rest of the document: the `prkit` section's verdict stays `goes`, and the other `prkit` rows (`:114`, `:155`) still list callers not yet moved, which is true: covered.

Rubric checks:
- **Declared PATTERN changes landed:** none are declared, so nothing is raised.
- **Commit messages and departures:** no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer is in the range, and none is needed. The board entry asks for no bug fix. The mail test's GitHub answers are restricted to what was recorded, not loosened.
- **Stencil wording:** no stencil is changed.
- **The repository's own rules:** `PATTERN-test-stand-ins` is met, as listed under change 1. `PATTERN-test-only-code` is met: all new code is in `_test.go` files or testdata.

Findings: none.

Tool calls:
1. Grep of docs, `pattern/` and `internal` for references to the mail test, ghrec and the recording name, plus `loomcli` rows in `loom-landing.md`. My context lacked any doc rows outside `loom-landing.md:187` that name the mail test or ghrec.
2. Read of `docs/research/no-fake-other-modules.md` lines 1-30 and 60-80, plus a grep of the range's commit messages for trailers. My context lacked the inventory's status claims about the GitHub stand-in and a trailer check.
