---
round: 1
focus:
  - "internal/shuttleengine/claudeengine/accountenv.go, accountrow.go, accountregistry.go: does every reader of the account registry (login check, usage token read, transcript reader, account listing) resolve the same config directory inside a closed area, and the host's home directory outside one? Does anything still read the home-folder directory inside an area?"
  - "internal/shuttleengine/claudeengine/accountenv.go onboarding seed: does the write to the area directory's .claude.json keep every other key, survive a missing, empty or malformed file without losing data, and stay inside the area's own folder with no write on the host's ~/.claude*?"
  - "internal/shuttleengine/claudeengine/startup.go and internal/shuttleengine/startupsetup.go: does the setup-screen classification read only text below the last input-box rule, so a ready session whose scrollback mentions a theme or login heading is never misread? Does it still hold that the theme picker's selection caret never counts as the ready marker?"
  - "internal/shuttleengine/run.go, wait.go, engine.go: does a StartupSetup state end the start at once as died, never relaunch, and still match ErrNotStarted? Check every return path of the liveness tick and the startup probe, and the completion-signal tripwire edit in the second commit."
  - "The setup-screen error's way forward: does it name the exact operator step (`lym claude login <account>` in an area shell reached with `lym reed attach`), and is the account named the run's own?"
  - "internal/reedengine/windowsize.go and its tests: the pane shell now starts with no startup file (bash --norc, zsh --no-rcs, fish --no-config) in an area session. Is the flag chosen correctly for each shell, does an unknown shell fall back safely, and is a non-area session left unchanged?"
  - "Scope against the board entry: the entry asks for seeded onboarding, a named login step or verb, a setup-screen error in place of 'the provider never became ready', a decision on ~/.bashrc, and area docs for the first boot. Does the diff make each, and does anything in it go beyond that (the usage token read and transcript reader changes, for one)?"
  - "docs/area-contract.md and docs/overview.md: does the first-boot description match the code's behaviour, and does it name the tooling that wrote the change?"
  - "Test economy in claudeengine/accountenv_test.go, startup_test.go, shuttleengine/startup_test.go and reedengine/windowsize_test.go: which tests duplicate one another's coverage or a public-surface test, and which guard data loss (the .claude.json merge) without a test?"
  - "Commit trailers: do the two Root-Cause trailers name the defect the diff removes rather than a symptom?"
---

Seed from the board entry (the decision record holds only its `## Goal`) and the commit messages of the range.
The change description at `_lym/landing/summary.md` is a claim to check, not read here.
