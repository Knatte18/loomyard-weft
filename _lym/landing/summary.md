# Hermetic git env refuses hosted origins and credential prompts

A test that wired a real record commit and push over a fixture whose origin is a github.com URL made git ask for credentials through the desktop askpass helper.
The run hung on the dialog until the test timeout.
The shared hermetic git environment only neutralised the operator's git config, so any test that wires a real push could repeat this.

`gitkit.HermeticGitEnv` now also sets, for every test binary and every process it spawns:

- `GIT_ALLOW_PROTOCOL=file:ext:http`, which refuses the https and ssh transports of a hosted origin before git connects;
- `GIT_TERMINAL_PROMPT=0`, so git never prompts on a terminal;
- `GIT_ASKPASS` and `SSH_ASKPASS` empty, so no askpass helper runs.

`TestPRReviewGateFailureMail` no longer sets these variables itself.
A new `TestHermeticGitEnv_RefusesHostedOriginsAndPrompts` pins that an https `ls-remote` is refused as a disallowed transport and that the prompt variables are set.
The package doc and `pattern/PATTERN-test-isolation.md` state the guarantee.

## Design decisions

- **ext and http stay allowed.**
  `GIT_ALLOW_PROTOCOL` overrides every `protocol.<name>.allow` setting, so a file-only list would break the tests that script an origin through an `ext::` command after setting `protocol.ext.allow`.
  Many tests, among them the `gitexec` transport classification tests, point origin at `http://127.0.0.1:1/...` to get a refused connection;
  several run in parallel and cannot set the variable per test.
  Plain http stays for them; GitHub's https and ssh transports are refused.
- **`SSH_ASKPASS` is cleared too.**
  An empty `GIT_ASKPASS` already stops git falling back to `SSH_ASKPASS`, and ssh transports are refused;
  clearing it also covers an ssh that an `ext::` command starts.

## Merge danger

**Door:** two-way
**Blast radius:** tests
