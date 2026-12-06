```yaml
lens: fix-consistency
outcome: reported
```

Two stale sibling texts: `docs/overview.md:1072` and `internal/areaengine/protocol.go:46`.

**Task:** check the F1 and F5 change set for sibling or twin text left stale. I found two findings.

1. **LOW** — `internal/areaengine/protocol.go:46`, the `VerbBeamStart` comment.
   - The comment says "its output in the worktree's output file". F5 changed this to one output file per start, and the answer's `Output` field carries its path.
   - Evidence: `BeamStartOutput` in `file.go` now takes `run`, and the files are named `beam-start-<worktree>-<run>.json`. The twin comments in `supervisor.go` and `areaengine/doc.go` were updated, but this one was not.

2. **LOW** — `docs/overview.md:1072`, the area section.
   - It says `lym config area` "shows and sets the switch like any hub key" and "is the one config verb that runs over an area hub from a host shell".
   - After F1, a host shell over an area hub takes only a single `--set enabled=true` or `--set enabled=false`, and every other form (`--print`, `--unset`, `--layer`, editor) is refused. The write runs no git and leaves the file uncommitted until the next board sync.
   - The doc still describes the full verb and the committed write. `internal/areacli/doc.go` was updated for this, but `docs/overview.md` was not.

**Checked and consistent:**
- The `BeamStartOutput` call sites: `supervisor.go`, `file.go`, and the glob in `area_test.go`. No other caller exists.
- The `exemptInvocations` entry for `config area` is kept, as the review asked.
- The `configCommandName` and `firstArg` exemption comments in `guard.go`.
- `SwitchNotice`, which `ConfigAreaFromHost` reuses, matches the notice the normal path prints.

**Tool calls (2):**
1. `grep` for the beam-start output-file and `config area` texts. My context did not show other files' prose or docs.
2. `sed`/`grep` on `docs/overview.md:1066-1084` and `protocol.go:44-48`, plus a PATTERN search. My context lacked those lines. The PATTERN search returned nothing.

No throwaway repositories were created.
