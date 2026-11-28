---
round: 1
focus:
  - "internal/gitkit/hermetic.go sets GIT_ALLOW_PROTOCOL=file:ext:http where the board entry under ## Goal asks for file: settle whether the entry's demand that a test run never reach the network still holds with http and ext allowed (an http:// origin on a hosted or other non-loopback host, including any redirect git follows), and whether the stated reasons for each extra transport match the tests that rely on it."
  - "internal/gitkit/hermetic.go, internal/gitkit/doc.go, pattern/PATTERN-test-isolation.md and _lym/landing/summary.md state what is refused (hosted origins, every credential prompt): settle whether each statement is true of the environment as set, for http:// URLs and for an ssh started through an ext:: command that can open the terminal itself."
  - "The new PATTERN-test-isolation bullet says the refusal applies for every test, while HermeticGitEnv reaches only binaries whose TestMain calls it: settle whether a test package outside that set (see the definition of git-spawning and the enforcement in cmd/lym/hermeticenv_test.go) can still run production git wiring and reach the network or prompt."
  - "The board entry asks to check whether any test relies on a non-file protocol: settle whether any existing test that points git at an https, ssh, git:// or scp-style origin, in any build tier, now passes or fails for a different reason than its name and doc comment state, or overrides these variables so that the shared guarantee does not apply to it."
  - "TestHermeticGitEnv_RefusesHostedOriginsAndPrompts in internal/gitkit/gitkit_test.go matches git's message text: settle whether the match holds under a non-English locale given what HermeticGitEnv pins, and whether the test's tier and placement follow the repository's test rules."
---

Seed focus for round 1, drawn from the decision record, the change description, the commit messages and the diff of the review range.
