```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, name the test that would fail if it broke.

**Per behaviour, the test that pins it:**
1. **`GIT_ALLOW_PROTOCOL` refuses an https origin before connecting:** `TestHermeticGitEnv_RefusesHostedOriginsAndPrompts`, its `ls-remote https://github.com/...` assertion (`internal/gitkit/gitkit_test.go:40-45`). Pinned.
2. **ssh and git:// refused:** no behavioural row. The exact value check `GIT_ALLOW_PROTOCOL == "file:ext:http"` (`internal/gitkit/gitkit_test.go:30`) fails if either transport is added to the list. Pinned by value.
3. **ext kept allowed:** the `gitexec` ext:: tests, for example `TestRun_RemoteBounds` (`internal/gitexec/gitexec_unix_test.go:28`, `:106`, `:143`, `:261`). They pass `protocol.ext.allow=always`, which `GIT_ALLOW_PROTOCOL` overrides, so dropping ext from the list fails them. Pinned.
4. **http kept allowed for refused loopback origins:** `internal/gitexec/transport_integration_test.go:27` and `internal/fabricengine/executor_test.go:27`. Both expect a connection failure, not a transport refusal. Pinned.
5. **`GIT_TERMINAL_PROMPT=0`, empty `GIT_ASKPASS`, empty `SSH_ASKPASS`:** only value checks (`internal/gitkit/gitkit_test.go:31-33`). No row shows that git, or an ssh started by ext, actually prompts nobody. The value checks fail if a variable is removed or changed, so the setting is pinned but the claimed effect is not.
6. **`TestPRReviewGateFailureMail` dropped its own `t.Setenv` calls** and now relies on the shared environment (`internal/loomcli/prreview_mail_integration_test.go:60-63`). Item 1's row covers that environment in the gitkit binary. The loomcli binary gets it only through its own `TestMain` call, which the guard in `cmd/lym/hermeticenv_test.go` enforces. Pinned.
7. **Every `lym` child of a test inherits the variables:** no row. The child gets them through `os.Environ()` inheritance (`internal/testkit/lymbin/lymbin.go:171`, `internal/gitexec/gitexec.go:374`), the same path the existing `GIT_CONFIG_*` variables already take untested. No new gap.

**Findings:**
- **NIT**, `consistency`, `internal/gitkit/gitkit_test.go:43`. The refusal row matches git's English text `transport 'https' not allowed`. That message is translatable, and `HermeticGitEnv` pins no locale (`internal/gitkit/hermetic.go:77-82`; a grep finds no `LC_ALL` or `LANGUAGE` anywhere in the repo). On a machine with git translations installed, the row fails although the refusal works. The repo's transport classifier already relies on English stderr (`internal/gitexec/transport_test.go:24-29`), so this follows existing practice. It is a NIT only.
- **LOW**, `design`, `internal/gitkit/gitkit_test.go:22-24`. The doc comment says the test checks that git "cannot prompt for credentials". The test only reads the three variables and never runs a git that would prompt. That is item 5's gap, the claimed prompt-free behaviour having no behavioural row. To fix it, add a row where git asks for http credentials against a loopback origin and fails at once naming the disabled prompt, or narrow the doc comment to "the prompt variables are set".

Tool calls: none; the inherited context held everything this lens needed.
