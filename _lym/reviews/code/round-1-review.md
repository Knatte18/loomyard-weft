---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/gitkit/hermetic.go:78
    summary: GIT_ALLOW_PROTOCOL is set to file:ext:http where the board entry asks for file, so a plain http:// origin on any non-loopback host is still reached over the network, against the entry's demand that a test run never reach the network; the record carries no added entry for the change
    fix: "Leave the code in place and defer to the run's parent, because the ruling is outside the fixer's write surface. The parent has two choices. (a) Accept file:ext:http as the result of the entry's own check of which tests rely on a non-file protocol: ext:: origins set protocol.ext.allow, which GIT_ALLOW_PROTOCOL overrides, and refused loopback origins at http://127.0.0.1:1 expect a connection failure. Under (a), the prose claims that no hosted origin is reached are reworded as F2 says. (b) Require file only. That means building a way for the ext:: tests and the loopback-http tests to widen the list per git command, because gitexec.childEnv copies os.Environ() and several of those tests run in parallel, so t.Setenv is closed to them. No such seam exists in the repository (not verified beyond gitexec.childEnv at internal/gitexec/gitexec.go:373)."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/gitkit/hermetic.go:3
    summary: "The file header says the environment \"reaches no hosted origin\", and the slice name promptlessNetworkFreeEnv calls it network-free. With http allowed, git still connects to an http:// origin on any host; only the https, ssh and git transports are refused."
    fix: "In internal/gitkit/hermetic.go, change line 3 to name what is refused, for example: \"It also refuses the https, ssh and git transports and stops git prompting for credentials.\" Rename the local promptlessNetworkFreeEnv at line 87 and its use at line 93 to a name that claims no network freedom, such as promptlessTransportEnv. Leave the godoc at lines 20-21 and the comment at line 69 as they are: they name the refused transports and are correct."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-test-isolation.md:10
    summary: "The new bullet says HermeticGitEnv refuses the transports and prompts \"for every test\", but the refusal reaches only test binaries whose TestMain calls it. The guard exempts allowlisted packages and every package whose test files carry no git-spawn token (cmd/lym/hermeticenv_test.go:29-37, 45-51, 122-125)."
    fix: "In pattern/PATTERN-test-isolation.md line 10, replace \"for every test\" with \"for every test binary whose TestMain calls it, which the first bullet requires of every git-spawning package\". Keep the bullet's second line."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/gitkit/gitkit_test.go:22
    summary: "The doc comment of TestHermeticGitEnv_RefusesHostedOriginsAndPrompts says it verifies that git \"cannot prompt for credentials\", but the test only reads the prompt variables' values and never runs a git that would prompt."
    fix: "In internal/gitkit/gitkit_test.go, rewrite lines 22-23 to say what the test checks: that the transport and prompt variables hold their hermetic values, and that git refuses an https origin before it connects. Keep line 24."
  - id: F5
    severity: NIT
    class: consistency
    origin: handler
    location: internal/gitkit/doc.go:37
    summary: "doc.go and HermeticGitEnv's godoc say the environment refuses \"every credential prompt\", but an ssh that an ext:: command starts still reads a password from /dev/tty when the test has a controlling terminal. An empty SSH_ASKPASS stops only its desktop dialog, which is all the inline comment at hermetic.go:76 claims."
    fix: "In internal/gitkit/doc.go line 37 and internal/gitkit/hermetic.go line 20, replace \"every credential prompt\" with \"every credential prompt git or an askpass helper makes\", or an equivalent that does not cover an ssh's own terminal prompt."
---

The diff does what the board entry asks, with one departure.
`HermeticGitEnv` now sets the terminal-prompt and askpass variables for every binary whose `TestMain` calls it.
Every `lym` and git child inherits them, because `gitexec.childEnv`, `lymbin` and the tmux server environments all start from `os.Environ()`.
The one test that set them itself no longer does.
`SSH_ASKPASS` is cleared, and the reason is given.
The departure is the protocol list: the entry names `file`, and the diff sets `file:ext:http` (F1).
The remaining findings are prose claims that run wider than the environment as set.

### [MEDIUM] GIT_ALLOW_PROTOCOL keeps http, so a hosted http origin is still reached

**Location:** `internal/gitkit/hermetic.go:78`

**Issue:** The board entry asks for `GIT_ALLOW_PROTOCOL=file` and says a test run must never reach the network.
The diff sets `file:ext:http`, justified in `_lym/landing/summary.md` and in the body of commit a649d9ab8.
The decision record has no added entry for the change, and no commit carries a `Pattern-Departure:` trailer.
The reasons hold against the tests.
`GIT_ALLOW_PROTOCOL` overrides `protocol.ext.allow`, which the ext:: tests in `internal/gitexec/gitexec_unix_test.go` and `internal/fabricengine/pushanchored_integration_test.go:782` set.
About twenty tests point origin at `http://127.0.0.1:1` and expect a connection failure, not a transport refusal.
A redirect from http to https is refused, because git limits redirects to the allowed protocols.
The first plain-http request to a non-loopback host still leaves the machine, though.
No test uses such an origin today, but the guarantee is narrower than the entry demands.
Choosing between the two remedies is the parent's call.

### [LOW] The hermetic.go header and slice name claim the environment reaches no hosted origin

**Location:** `internal/gitkit/hermetic.go:3`

**Issue:** "It also reaches no hosted origin" and `promptlessNetworkFreeEnv` are false for an `http://` origin on any host.
The godoc at lines 20-21 and the comment at line 69 name the refused transports and are correct.

### [LOW] The PATTERN bullet says "for every test"

**Location:** `pattern/PATTERN-test-isolation.md:10`

**Issue:** The refusal reaches only binaries whose `TestMain` calls `HermeticGitEnv`.
`cmd/lym/hermeticenv_test.go` requires that call of every package whose test files carry a git-spawn token, but allowlisted packages and packages without such a token are exempt.
A test package that runs production git wiring with no `exec.Command`, `gitexec.Run`, hubforge or gitkit spawn in its test files would get no refusal.
The gap is narrow, since nearly every repository-driving fixture is such a token, but the rule document overstates it.

### [LOW] The new test's doc comment claims a prompt check the test does not make

**Location:** `internal/gitkit/gitkit_test.go:22`

**Issue:** The test checks the four variables' values and that an https `ls-remote` is refused.
It never runs a git that would prompt, so "it cannot prompt for credentials" overstates the check.
The value checks still fail if a prompt variable is removed or changed.

### [NIT] "every credential prompt" covers an ssh that opens the terminal itself

**Location:** `internal/gitkit/doc.go:37`

**Issue:** `GIT_TERMINAL_PROMPT=0` and an empty `GIT_ASKPASS` stop every prompt git itself makes.
An ssh started through an ext:: command reads from `/dev/tty` when one is open, and neither variable governs that.
No test starts such an ssh, so this is wording only.

## Rejected

- Locale of the refusal match in `TestHermeticGitEnv_RefusesHostedOriginsAndPrompts` (code-tests NIT): git translates "transport '%s' not allowed", but the repository pins no locale anywhere, and its production transport classifier matches English git stderr too (`internal/gitexec/transport_test.go:24-29`). The test follows the repository's convention, so this is not a defect of the diff.

## Focus departures

None. The focus entries were settled as follows.
1. http and ext: the stated reasons match the tests, a redirect to https is refused, and a plain-http hosted origin is still reached (F1, F2).
2. What is refused: true for https, ssh and git, false for http hosts and for an ext-launched ssh's terminal prompt (F2, F5).
3. "for every test": overstated (F3).
4. Existing tests with https, ssh or scp-style origins now fail for no different reason. `TestPRReviewGateFailureMail` is still refused at once, and the rest only parse URLs or hand them to fakes; none overrides the variables.
5. Locale: rejected above. Tier 1 fits a test that spawns git, and its placement beside `TestHermeticGitEnv_QuietAndPinned` follows the package's layout.
