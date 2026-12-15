---
round: 1
focus:
  - "internal/shuttleengine/claudeengine/tentconfig.go and tentaccount.go: does the stand-in .credentials.json written before each confined start hold no real token and a far-ahead expiry, and is it written on every confined start path (start, resume, relaunch, crash resume)?"
  - "internal/tenting/agentpolicy/grants.yaml against tenter's fixture shape: login_file placeholder, anthropic route Authorization from claudeAiOauth.accessToken, no authorization_tokens, no account-login read-only entry; does the parity test (agentpolicy_hub_linux_test.go, tenting_test.go) still compare what it says?"
  - "Separation of the confined CLAUDE_CONFIG_DIR from the unconfined sessions' login (lymdirs/dirs.go, accountenv.go, accountregistry.go, resume.go, transcriptread.go, loginrenew.go): can the real login still lie inside a confined session's config dir, and do resume and transcript reads follow the moved dir?"
  - "go.mod and go.sum bump: does it land on the tenter release carrying dfd1564, and do docs (docs/tenter-network.md, doc.go files) match the new behaviour?"
  - "Tests in tentaccount_test.go, tenter_test.go, resume_test.go and smoke_broker_test.go: do they still check what their names say, and is the new test volume economical?"
---

Seed focus for round 1 drawn from the decision record's Goal and the diff stat. Scope, Decisions and Acceptance sections are empty, so the Goal's four numbered steps are the answer key.
