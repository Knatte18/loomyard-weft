# Card 2 — area-file

**Create:**
- `plan:internal/lymdirs#AreaDirName` -> `const AreaDirName = "area"`
- `plan:internal/areaengine#File` -> `type File struct`
- `plan:internal/areaengine#LoadFile` -> `func LoadFile(path string) (File, error)`
- `plan:internal/areaengine#WriteFile` -> `func WriteFile(path string, file File) error`
- `plan:internal/areaengine#StateDir` -> `func StateDir(userStateDir, hubKey string) string`
- `plan:internal/areaengine#SupervisorSocket` -> `func SupervisorSocket(stateDir string) string`
- `plan:internal/areaengine#TokenFile` -> `func TokenFile(lymConfigDir, hubKey string) string`
- `plan:internal/areaengine#HubAreaDir` -> `func HubAreaDir(hubPath string) string`
- `plan:internal/areaengine#Proc.IsAreaHub` -> `func (p Proc) IsAreaHub(lymConfigDir, hubKey string) (bool, error)`
- `plan:internal/areaengine_test#TestFile` -> `func TestFile(t *testing.T)`

**Edit:**
- `internal/areaengine/doc.go`
- `internal/areaengine_test#TestProcScopeHoldsProcess`

**Uses:**
- `internal/lymdirs/doc.go`
- `internal/areaengine#AreaFilePath`
- `internal/areaengine#Proc.ScopeHoldsProcess`

**Intent:** Export the area file type and loader the host-exit part builds on (Scope: "Exports … the area file type and loader"), and name the area's own directories.

`File` holds the keys D2 names, as YAML through `gopkg.in/yaml.v3`, each tag one named constant:
`read`, `write`, `exec` and `connect` path lists, `tmux` (optional path), `shortname`, `repository`, `deploy` and `deploy_branch`.
It has no barrier key.
`LoadFile` is the file's sole reader; it decodes with known fields only, so a key the type lacks, a barrier key among them, is refused naming the file and the key, with the way forward to correct the file by hand, or remove it and run `lym area init` (which refuses while the file exists).
It refuses a list entry that is not an absolute clean path, and an empty `shortname`.
`WriteFile` writes the whole file atomically (temp file and rename in the same directory, mode 0600); only `lym area init` calls it (card 12).
No `configengine` module and no hub layer holds any of these keys (D2).

Names, each derived from one constant:
- `lymdirs.AreaDirName` = `area`, the directory name used both under the per-user lym state directory and under the hub's `.lym` directory (`PATTERN-lym-files`: names only via `lymdirs`).
- `StateDir` answers the area state directory `<userStateDir>/area/<hub key>` (D3), which holds the supervisor record, its socket, the relay's files and nothing the area writes.
- `SupervisorSocket` answers `supervisor.sock` in the state directory (D6: unwritable inside).
- `TokenFile` answers `<lymConfigDir>/area-token-<hub key>/token` (D11); the directory holds the token file alone.
- `HubAreaDir` answers `<hub>/.lym/area`, which holds the area's engine config directories and Go caches (D6, D10), through `fabriclayout.HubScratchDir`.

`Proc.IsAreaHub` is D2's area-hub test, the one every later card uses to tell an area hub: true when the area file `AreaFilePath(lymConfigDir, hubKey)` exists or `ScopeHoldsProcess(hubKey)` finds a process in a scope of the area, whether or not the file still exists.
So a hub whose file was removed while a pane lives stays an area hub, and `lym area stop` and the refusals over it still find it.

The package doc's Bound sentence, "reads no area file's content and starts no area", is replaced: the package now owns the area file's one reader and writer and names the area's directories; later cards add the ruleset, the supervisor and its client.

`TestFile`, tier0, under 0.1 seconds added to one `tier0` run: a written file loads back equal; a file with a `barrier` key, with a relative `read` entry, and with no `shortname` is each refused naming the key or entry; each name function answers the literal path for a fixed input (`/s/area/lym-hub-0123abcd`, `/s/area/lym-hub-0123abcd/supervisor.sock`, `/c/lym/area-token-lym-hub-0123abcd/token`, `/h/.lym/area`).
`TestProcScopeHoldsProcess`, tier0, gains rows under 0.05 seconds over its recorded proc trees and a temp config directory passed as `lymConfigDir`: a hub with an area file and no scope process is an area hub; one with no file and a process in its pane scope is one; one with neither is not.

**ImpactSummary:** Only new members in areaengine and one new lymdirs constant; the doc's bound sentence changes, no existing caller is touched.
