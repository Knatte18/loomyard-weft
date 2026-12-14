```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fixer carried out as proposed.

1. **MEDIUM** — F11, `internal/hubview/runaction.go`, the `len(ended) == 0` branch in `serveEnd`.
   - On Windows every end action now answers 422 "nothing was ended for pid N; way forward: take the end again after the next refresh". Taking it again can never work.
   - Evidence: `ender.end` returns `nil, nil` whenever `goos == "windows"` (`internal/runproc/end.go:227-228`), so `EndRecord` never returns an entry there.
   - Before the change it claimed "done", which was also false. The new way forward is one the code cannot carry out.
   - A platform-aware refusal that names `taskkill /PID <pid> /T /F` would hold. `errors.ErrUnsupported` from `e.stats()` also returns an empty list.

2. **LOW** — F4, the `devFiles` comment in `internal/hubview/dev.go` and the new line in `docs/hub-view.md`, "A link that leaves the directory is not followed."
   - `os.Root` also refuses every absolute symlink, including one that points inside the directory. A developer who links `static/view.css` or `templates/x.html` by absolute path now gets a 404. A linked non-named template silently falls back to the built-in copy.
   - Evidence: the Go `os.Root` contract says "symbolic links must not be absolute". `parse` skips a file whose `fs.Stat` fails.
   - The text should say that an absolute link is not followed either.

No other case found for the remaining findings.

Tool calls, each for something my context lacked:
- `grep` of `internal/viewcli/hubs.go`, `internal/hubview/hub.go` and `fabricengine.ConfigDirs`: which config layers the header's slot count loads from; `hubs.go` had not been read.
- `grep` of `ender.end` in `internal/runproc/end.go`: what `EndRecord` returns; only its doc comment had been read.
- `grep` of `gateslot.LoadConfig`: how it treats an absent file and the machine override; its body had not been read.

No throwaway repository created.
