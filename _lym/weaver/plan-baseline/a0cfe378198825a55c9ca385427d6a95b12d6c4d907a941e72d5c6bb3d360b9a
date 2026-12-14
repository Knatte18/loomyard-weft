# Card 4 — plugin-mirror

**Create:**
- `plan:internal/lymrelease#MirrorFiles` -> `func MirrorFiles(root, sourceRel string, files []string, target string) error`
- `plan:internal/lymrelease#copyEntry` -> `func copyEntry(src, dst string) error`
- `plan:internal/lymrelease#PluginFile` -> `type PluginFile struct`
- `plan:internal/lymrelease#WritePluginTar` -> `func WritePluginTar(w io.Writer, root, sourceRel string, files []PluginFile) ([]TreeFile, error)`
- `plan:internal/lymrelease#ExtractPluginTar` -> `func ExtractPluginTar(r io.Reader, dir string) ([]string, error)`
- `plan:internal/lymrelease#InstalledPluginsPath` -> `const InstalledPluginsPath = ".claude/plugins/installed_plugins.json"`
- `plan:internal/lymrelease#PluginCacheDir` -> `func PluginCacheDir(home string, ref PluginRef) string`
- `plan:internal/lymrelease#PluginInstalled` -> `func PluginInstalled(home string, ref PluginRef) (bool, error)`
- `plan:internal/lymrelease#Machine` -> `type Machine struct`
- `plan:internal/lymrelease#Holds` -> `func Holds(machine Machine, manifest Manifest) (bool, error)`
- `plan:internal/lymrelease#TestMirrorFiles_ReplacesTargetWithExactlyTheListedFiles` -> `func TestMirrorFiles_ReplacesTargetWithExactlyTheListedFiles(t *testing.T)`
- `plan:internal/lymrelease#TestHolds` -> `func TestHolds(t *testing.T)`

**Delete:**
- `tools/deploy#mirrorFiles`
- `tools/deploy#copyEntry`
- `tools/deploy#TestMirrorFiles_ReplacesTargetWithExactlyTheListedFiles`

**Edit:**
- `tools/deploy#syncPlugins`
- `internal/fslink_test#allowedLinkCalls`
- `pattern/PATTERN-lym-files.md`

**Extends:**
- `internal/lymrelease/doc.go`

**After:**
- `2-release-manifest`

**Intent:** Move the plugin mirror out of `tools/deploy` into `internal/lymrelease`, and add the plugin tar and the verified-release check (D1).

- `MirrorFiles` and `copyEntry` are `tools/deploy`'s `mirrorFiles` and `copyEntry` moved unchanged, `MirrorFiles` exported; `syncPlugins` calls `lymrelease.MirrorFiles`.
  `TestMirrorFiles_ReplacesTargetWithExactlyTheListedFiles` moves with them unchanged but for the call, so the deploy's mirror keeps its test;
  `tools/deploy/main_test.go`'s header stops naming the plugin mirror.
  The mirror never writes Claude Code's installed-plugins record.
- `copyEntry` keeps its raw `os.Symlink`, so `allowedLinkCalls`'s entry `tools/deploy/main.go:os.Symlink` becomes the key of the lymrelease file that holds `copyEntry`, with the same reason;
  `pattern/PATTERN-lym-files.md`'s Filesystem links section names that file in place of `tools/deploy/main.go`,
  and says that `ExtractPluginTar` creates a tar's symlink entry through `os.Root.Symlink` for the same reason.
  The link scan matches calls on the `os` package alone, so that call takes no key in `allowedLinkCalls`.
- `PluginFile` is one tracked file of a plugin as `git ls-files -s` lists it: its repository-relative slash path and its git mode.
  `WritePluginTar` writes a tar of the files under `sourceRel`, read from `root`, with each entry's path relative to the plugin root and its mode taken from the git mode (0644, 0755, or a symlink entry carrying the link text), and returns their `TreeFile`s for `TreeHash`,
  a symlink's content being its link text, as card 2's `TreeFile` states.
- `ExtractPluginTar` unpacks such a tar into `dir` with those modes and returns the extracted files' relative paths, for `MirrorFiles` over that tree.
  An install reads a tar it has not yet checked through it,
  so it refuses an entry that is not a regular file, a directory or a symlink,
  and writes only through an `os.Root` on `dir`, so neither an entry's name nor an earlier symlink entry reaches outside `dir`.
- `InstalledPluginsPath` is Claude Code's installed-plugins record under the home directory.
  `PluginInstalled` reads it read-only and reports whether it holds the key `<name>@<marketplace>` with an entry of the ref's version; a missing record names nothing.
  `PluginCacheDir` returns `<home>/.claude/plugins/cache/<marketplace>/<name>/<version>`, the directory `syncPlugins` mirrors into.
- `Machine` holds a receiving or signing machine's facts: its `Dirs`, the paths of the installed `lym` and `lymfarm` (`selfexec.LymBinary` and `selfexec.FarmBinary` in production) and its home directory.
- `Holds` is the verified-release check over a manifest already verified: the installed `lym` and `lymfarm` hash to the manifest's values,
  and the plugin matches its tree hash through `DiskTree` over `PluginCacheDir` when `PluginInstalled` names it.
  A plugin the record does not name counts as matching; one it names whose cache version directory is missing or differs does not.

The package doc gains the verified-release paragraph: the installed files, the record that decides whether the plugin counts, and that a dev build or a later hand deploy leaves the machine holding none.

`TestHolds`, tier0, over a `Machine` in `t.TempDir()`, has rows: installed binaries and a mirrored plugin that match hold; a `lym` that differs does not; a plugin the record does not name holds;
a plugin mirrored once through `ExtractPluginTar` and `MirrorFiles` holds, and still holds after its files are chmodded to 0700/0600 as a mirror under umask 077 writes them;
a plugin the record names whose cache version directory is missing does not hold.
The two tests add about one second to a tier0 run.

**ImpactSummary:** Moves deploy's mirror into lymrelease with its one caller `syncPlugins` and its test; the fslink allowlist key and its PATTERN background follow the move.
