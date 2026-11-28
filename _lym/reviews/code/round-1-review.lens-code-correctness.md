```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each branch the diff adds or changes with a concrete input to check whether the result is right.

**Per function or branch: case run, verdict**

1. `HermeticGitEnv`, new setenv loop (`internal/gitkit/hermetic.go:77-87`).
   - Case: first call, then a second call through the `sync.Once`. The four `os.Setenv` calls run once. A failing `os.Setenv` panics, the same as the existing config setenvs.
   - Correct.
2. `GIT_ALLOW_PROTOCOL=file:ext:http` on an https origin (`https://github.com/...`).
   - Case: `ls-remote` gives `fatal: transport 'https' not allowed` before any connect.
   - Correct.
3. The same setting on the ssh forms.
   - Case: `git@github.com:o/r.git` and `ssh://git@github.com/o/r.git` both give `transport 'ssh' not allowed`. `git://github.com/...` gives `transport 'git' not allowed`.
   - Correct. git:// is refused too, beyond the "https and ssh" the comments name.
4. The same setting on the loopback http origins tests use (`http://127.0.0.1:1/x`).
   - Case: `Failed to connect to 127.0.0.1 port 1 ... Could not connect to server`. This is still a connection failure, which the gitexec transport classifier matches (`internal/gitexec/transport_test.go:29`).
   - Correct.
5. The same setting on ext:: origins in tests that set `protocol.ext.allow=always`.
   - Case: man git says `GIT_ALLOW_PROTOCOL` acts as if each listed protocol were `always`, overriding any config. Listing ext keeps those tests (`internal/gitexec/gitexec_unix_test.go:106`, `internal/fabricengine/pushanchored_integration_test.go:782`) working. A file-only list would have refused them.
   - Correct, and the reason given for keeping ext holds.
6. The same setting on a plain `http://` origin on a hosted, non-loopback host.
   - Case: http is allowed, so git connects to the remote host over the network. A redirect to https is refused, because the redirect protocols follow the allow list. The first request still leaves the machine.
   - Not as claimed. The behaviour fails the board entry's "must neither reach the network", and the file header at `internal/gitkit/hermetic.go:3` says "It also reaches no hosted origin". No test uses such an origin: every `http://` in the tests is `127.0.0.1`.
7. `GIT_ASKPASS=""` and `GIT_TERMINAL_PROMPT=0` when git needs a credential.
   - Case: an empty `GIT_ASKPASS` is set but blank, so git falls back neither to `core.askPass` nor to `SSH_ASKPASS`. The terminal prompt is disabled, so git dies with "terminal prompts disabled" and does not hang.
   - Correct.
8. `SSH_ASKPASS=""` with an ssh started by an ext:: command.
   - Case: the empty value stops the askpass dialog. With a controlling tty, as in an agent pane, OpenSSH reads a passphrase or password from `/dev/tty` itself, and `SSH_ASKPASS` does not govern that prompt.
   - Partly correct. The comment at `hermetic.go:76` only claims the desktop dialog, which holds. The wider "every credential prompt" claims are not mine to judge.
9. `TestHermeticGitEnv_RefusesHostedOriginsAndPrompts`, the env loop (`internal/gitkit/gitkit_test.go:29-38`).
   - Case: a variable that is unset, or set to the wrong value, gives `set=false` or a mismatch, and `t.Fatalf` stops the test before git spawns. The empty-string values are told apart from unset through `LookupEnv`.
   - Correct.
10. The same test, ls-remote branch (`gitkit_test.go:40-45`).
    - Case: under the fixed env, err is non-nil and the output contains the English message, so the test passes. Under an env without the fix, the loop has already stopped the test. A git whose message is translated would make the substring check fail with the transport still refused. The repo pins no locale anywhere (grep for `LC_ALL`/`LANG` found none) and the production classifier also matches English stderr.
    - Correct under the repo's English-git norm.
11. `TestPRReviewGateFailureMail`, the removed `t.Setenv` calls (`internal/loomcli/prreview_mail_integration_test.go:61-78`).
    - Case: the package's `TestMain` now provides a stricter-or-equal env. https is still refused, so the github.com origin set at line 78 fails at once as before. The updated doc comment, that only the strand variable is process-global, is accurate.
    - Correct.

**Findings**

- **LOW, design.** Location: `internal/gitkit/hermetic.go:3` (and the variable name `promptlessNetworkFreeEnv` at `:87`).
  - Summary: the header says the environment "reaches no hosted origin", and the variable name says it is network-free. With http allowed, a plain `http://` origin on any hosted host is contacted over the network. Only https, ssh and git are refused.
  - Evidence: `hermetic.go:78` sets `file:ext:http`, and my ls-remote run showed http is attempted, not refused. The claim holds only for loopback http.

Tool calls:
1. Bash: ran `ls-remote` under the new env against scp-style, ssh://, git:// and loopback http URLs, and read the `GIT_ALLOW_PROTOCOL` man entry. My context had only the https case and none of the documented override semantics.
