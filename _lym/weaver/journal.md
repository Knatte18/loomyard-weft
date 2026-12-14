## Batch 01-release-dir-names, attempt 1

The static link flags apply to the production lym on every OS, as card 11 asks. The macOS linker has no `-static`,
so a production deploy there would likely fail to link; this is untried, and the parent decides whether it matters.
D2's container check is still to be run by the operator: the command and image are in the doc comment of
`TestBuildCommand_ProductionLymLinksStatically` in tools/deploy/main_test.go.
The comment lint rejects a comment line broken mid-phrase, so write one short sentence per line.

Reads:
- `internal/lymdirs/dirs.go` lines 26-76: the credential directory names and the release, pin and key file names
- `tools/deploy/main.go` lines 52-205: run, buildProgram, programs(dev), buildCommand, installPrograms and installBinary
- `tools/deploy/main.go` lines 272-392: marketplace parse, syncPlugins, mirrorFiles and copyEntry, the plugin mirror
