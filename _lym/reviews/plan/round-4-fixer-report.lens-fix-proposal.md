```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals for F19 and F20 as carried into card 8.

**F19:** no findings. `tmuxkit.Main` refuses a positional first argument before doing anything else (`internal/testkit/tmuxkit/tmuxkit.go:135-141`), so dispatching the marker ahead of it is required, and the child inherits the parent's hermetic environment.

**F20:** one finding.

- **LOW.** Changed text: card 8, **Guard allowlists** ("`run.go` keeps `--show-toplevel`") and the new `enforcementAllowlist` entry.
  - **Summary:** the entry admits a production `rev-parse --show-toplevel` read that `PATTERN-cwd-resolution`'s background bans without qualification, and neither card 8 nor the overview's `## PATTERN changes` touches that text.
  - **Evidence:** `pattern/PATTERN-cwd-resolution.md` says "Every cwd or worktree-root query goes through `lymcwd.Getwd()` or `Resolve()`; raw `os.Getwd` and `git rev-parse --show-toplevel` are banned elsewhere."
  - The existing allowlist entries read a working directory or only list the flag (`internal/fabricengine/refscanner.go`'s reason); none of their reasons describes running `--show-toplevel`.
  - **Counter-evidence:** the allowlist already holds exceptions that the sentence does not mention, and the reviewer judged an entry enough. `lymcwd` cannot take over this read cheaply, since its import list in the same file excludes `gitexec`.
  - **Possible change:** either add a clause to that bullet for the shim's read of an agent-named repository (`pattern/PATTERN-cwd-resolution.md` under card 8's **Edit**, declared as a PATTERN change), or leave it as is.

Outside my lens: the `excludedModules` reason cites `internal/gitshim`'s and `internal/creelcli`'s tests, but neither runs the `gitshimcli.Command` wiring itself.

Tool calls:
1. Read `HermeticGitEnv` and `tmuxkit.Main`; my context had only `reexecguard.go`.
2. Read `pattern/PATTERN-cwd-resolution.md` and `lymcwd.Getwd`; my context had only the `PATTERN.md` entry line and the signature's doc.

No throwaway repositories created.
