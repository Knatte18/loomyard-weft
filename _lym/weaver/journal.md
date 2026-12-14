## Batch 01-release-wire-names, attempt 1

The names exist now: frames 21-24, ReleaseHeld, ReleasePush, Repin, ReleaseRefusal, the Hello's appended fields,
RefuseReleaseMode, RefusePreviousFlag, FarmPreviousReleaseDirName and FarmRepinMarkName.
internal/farmwire/doc.go already states that a farm setting Releases refuses every UpdateRequest; later cards build that behaviour.
The gate runs a comment lint over the diff (lym loom lint-comments --base <sha>) that rejects long or mid-sentence-wrapped comment lines.

Reads:
- `internal/farmwire/messages.go`: Frame type constants, the Hello and every message struct, the release ones included
- `internal/farmwire/pairing.go` lines 16-60: Start script constants: modes, mode flags, probe exit codes
- `internal/farmwire/doc.go` lines 105-165: Update, Release, Frozen messages and Start script sections
- `internal/lymdirs/dirs.go` lines 520-560: The farm install directory's file and directory names
