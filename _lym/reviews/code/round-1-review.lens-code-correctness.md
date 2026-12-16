```yaml
lens: code-correctness
outcome: reported
```

Task: review the correctness of the code this diff changes (lens code-correctness).

**Cases run**

`internal/reedcli/attach.go:50`, `Args: cobra.NoArgs`. Cobra's `execute` runs `ParseFlags`, then the help check, then `ValidateArgs`, then the persistent pre-runs, then `RunE`.

| Input | Trace | Result |
| --- | --- | --- |
| `reed attach` (no args) | `len(args) == 0`, so `NoArgs` returns nil and the pre-run and `RunE` run as before | correct |
| `reed attach help` | args are `["help"]`, so `NoArgs` errors before the root or reed pre-run; `RunRootCtx` writes the envelope `unknown command "help" for "lym reed attach"` and returns 1 | correct |
| `reed attach -- --help` | pflag leaves `["--help"]` as a positional and the help flag unset; refused as above | correct |
| `reed attach ""` | `len(args) == 1`, so it is refused, naming `""` | correct |
| `reed attach --help` and `reed attach help --help` | `helpVal` is true, so `ErrHelp` returns before `ValidateArgs`; help prints and nothing boots | correct |
| `reed attach help` inside a tent | the usage error comes before the tent refusal; exit 1 either way and tmux is not reached | correct |
| `lym a help` and `lym a -- --help` | `routeWords` sends the words to the last argv; the inner root refuses and `runArgvs` returns 1 | correct |
| `lym s help` | adopt and beam start run first, then attach refuses with 1; this is the documented shortcut behaviour | correct |

No state is left behind on the refusal path, because nothing is resolved, seeded or booted before `ValidateArgs`. The error is not swallowed: `RunRootCtx` turns it into the envelope.

`cmd/lym/exitcode_test.go`, the new row and `t.Chdir(t.TempDir())`:

| Case | Trace | Result |
| --- | --- | --- |
| New row with the fix | exit 1, error contains "unknown command"; it passed in the gate run in my context (171 passed, 0 failed, 1 skipped) | correct |
| New row without the fix | the reed pre-run calls `lymcwd.Resolve` on the temp dir, gets `ErrNotAGitRepo` and aborts with exit 1; `RunE` stops on `ShouldAbort`; the exit check passes, but `RequireErr` fails because "not a git repository" lacks "unknown command". Traced from the code, not run | fails as intended, reaches no tmux |
| Existing rows (`bogus`, `bogus list`, `update`) after the chdir | root refuses them without reading the cwd | correct |
| Cleanup order | `TempDir` is registered before `Chdir`, so the cwd is restored before the directory is removed | correct |
| Parallelism | neither the test nor its rows call `t.Parallel`, as `t.Chdir` requires | correct |

`internal/reedcli/doc.go` and the two `docs/research` files hold no executable code.

**Findings**

None.

**Tool calls**

None.
