# Stop test git using https or ssh and prompting for credentials

`gitkit.HermeticGitEnv` now keeps a test's git off the https, ssh and git transports and stops it asking for credentials.
Before, it only replaced the git config.
A test that wired a real push over a fixture with a github.com origin opened a desktop askpass dialog
and hung until the test timeout.
Such a push now fails at once.

Closes #299

The function now also sets these, which child processes of the test binary inherit:

- `GIT_ALLOW_PROTOCOL=file:ext:http`
- `GIT_TERMINAL_PROMPT=0`
- `GIT_ASKPASS` empty, which also keeps git from running the helper `SSH_ASKPASS` names
- `SSH_ASKPASS` empty, so an ssh started by an `ext::` origin opens no desktop dialog

`TestPRReviewGateFailureMail` drops its own copies of the first three.
A new test in `internal/gitkit` checks the four values and that git refuses an https origin.
The package doc and `pattern/PATTERN-test-isolation.md` state the new guarantee.

## Design decisions

- The issue asked for `GIT_ALLOW_PROTOCOL=file`; `ext` and `http` stay allowed as well.
  Some tests script an origin's answer through `ext::`, and the variable overrides their `protocol.ext.allow` setting.
  Others point origin at a refused loopback port over http and expect a connection failure.
- The guarantee covers test binaries whose `TestMain` calls `HermeticGitEnv`.
- An ssh started by an `ext::` origin can still prompt on a controlling terminal.

## To check by hand

- `internal/gitkit/hermetic.go`: because `http` is in `GIT_ALLOW_PROTOCOL`,
  git still connects to a plain `http://` origin on a non-loopback host.
  A test run can therefore still reach the network, which the issue says it must not.
  Decide whether that gap is acceptable.

## Merge danger

**Door:** two-way
**Blast radius:** tests
