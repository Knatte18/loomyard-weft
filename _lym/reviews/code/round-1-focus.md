---
round: 1
focus:
  - "`prreview_mail_integration_test.go`: does the replay's answer selection give the row the pre-edit status before its PATCH and the edited status after it, on every poll of every table row, and would the test fail if the row skipped the edit, sent other text or sent it twice?"
  - "`prreview_mail_integration_test.go`: does the `Unanswered` cleanup run after every goroutine that can send a request has stopped, and does an unanswered request fail the test even when the row swallows the replay's error?"
  - "`prreview_mail_integration_test.go`: compare with the base version and the `prkit.API` defaults. Does each row still reach and check the behaviour its name and doc comment state, now that the status carries recorded values and other client calls are limited to what the recording holds?"
  - "`testdata/pull-request-edit.json`: does it hold any secret or personal value that should have been stripped, and do its placeholders and literals (including the pull request number, base `main` and `{base}...{head}` in `compare_url`) replay correctly under bindings other than the recorded ones?"
  - "`recordings_test.go`: for each gap the answer key lists (replayed transport failure text, dropped 401, failed body read, kept redirect, rate-limit and OTP headers), would the new test fail if that behaviour in `ghrec.go` or `record.go` broke, are its expected values independent of the code under test, and does an existing test already cover it?"
  - "Do comments or docs in the repository still say that no recording exists, that the replay or real-GitHub test never ran, or that the mail test drives `prkit.API`, and does the changed `loom-landing.md` row agree with the rest of that document?"
  - "`_lym/landing/summary.md`: check each claim against the diff and the recording, including the recorded sequence, the write-mode replay condition, the placeholder remarks and the `Merge danger` door and blast radius."
---
Seed focus for round 1, set before any review of the diff.
The entries add to ordinary diff review and do not narrow it.
