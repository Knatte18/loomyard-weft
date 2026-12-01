```yaml
lens: code-correctness
outcome: reported
```

Task: run the code-correctness lens over the diff's changed functions and branches.

**Functions and branches, with the case run for each**

- `fsx.AtomicWriteBytes` as now called from `Set`, `Unset`, `setEntries`, `setSparse`, `scaffoldIfMissing`, and the restores in `Edit` and `EditPath`:
  - Rename fails: the deferred `os.Remove(tmpPath)` removes the temp file, and `Set` calls `removeIfScaffolded`. Correct.
  - Parent directory missing: `MkdirAll` runs first. Correct.
  - Mode: `CreateTemp` gives 0600 where the old code wrote 0644. This is a behaviour change, and the summary states it. Git records only the exec bit, so tracked files are unaffected. Correct apart from that one stated difference.
  - Symlinked target: the rename would replace the link. No production code creates a symlink over a config file, so the case cannot arise. Correct.
- The `Edit` and `EditPath` restore branches with an empty save: the error from `AtomicWriteBytes` is dropped, as `os.WriteFile`'s was before. Same behaviour as before.
- `Unset` with the last key in the file: `yamlengine.RemoveKeys` returns `[]byte{}`, and `AtomicWriteBytes` writes a zero-length file that stays on disk. That file is the input for finding F1.
- `rereadListenerConfig`, hub file absent: `ReadFile` fails, the check skips it, `LoadConfig` returns `ErrConfigAbsent`, and the last config is kept. Correct.
- `rereadListenerConfig`, hub file empty while a writer has it truncated: the last config is kept. Correct.
- `rereadListenerConfig`, hub file `"\n  \n"`: the last config is kept. Correct.
- `rereadListenerConfig`, hub file `farm: [`: `LoadConfig` fails and the last config is kept. Correct.
- `rereadListenerConfig`, machine file empty and left that way: the last config is kept on every reread, for as long as the file stays empty. Wrong; see F1.
- `rereadListenerConfig`, file truncated after the emptiness check but before `LoadConfig` reads it: the template is loaded, the farm reads as off, and the listener drains. The window is narrower than before but still open; see F2.
- `rereadListenerConfig`, file caught partly written (header lines only): the empty check does not catch it, so the template fills the rest and the listener drains. Writes from `configengine` no longer pass through this state, but an editor's in-place save can. Folded into F2.
- `runFarmListen`, first read with the hub file empty: `LoadConfig` returns the template, and the verb refuses with "`gate.farm.enabled` is false; way forward: run `lym config gate --set …=true`". There is no last config to fall back on, so refusing is right, but the message is misleading; see F3.
- `TestSet` with the new `SameFile` assertion: rows that expect an error return before reaching it. Every successful row writes through a rename, so it gets a new inode. Correct.

**Findings**

**F1**
- Severity: MEDIUM
- Class: design
- Location: `internal/gatecli/farm.go:179-184` (`rereadListenerConfig`)
- Summary: A config file that is legitimately empty, not caught mid-write, freezes the listener on its last config. A real `gate.farm.enabled` false or a new `gate.farm.listen` then never drains it.
- How the empty file arises: `Unset` of a file's last key writes a zero-length file that stays on disk (`internal/yamlengine/layers.go:476-477`, `internal/configengine/set.go:146`).
  - `gate.farm.listen` is a machine-layer key (`internal/gateslot/config.go:203`), so a machine file holding only that key is the usual case. `lym config gate --layer machine --unset farm.listen` leaves it empty.
  - A hub file whose last key is unset also ends up empty; the header is dropped.
  - `ConfigFiles` lists any machine file that exists (`internal/gateslot/config.go:225-228`). From then on, every reread returns `last` (`farm.go:180-182`), and `listenerDrainCause` never sees a later change in the hub file.
- This is the stale config the focus asks about, kept through a genuine change.

**F2**
- Severity: LOW
- Class: design
- Location: `internal/gatecli/farm.go:179-185`
- Summary: The emptiness check and `LoadConfig` read each file separately, so the guard has a race.
  - A truncation that lands between the two reads still loads the template and drains.
  - A file caught part-written, holding only its header, passes the check and loads as farm off.
- The guard therefore narrows the window rather than closing it for in-place writers outside `configengine`.
- Evidence: `farm.go:180` reads the file; `farm.go:185` reads it again through `LoadConfig` (`internal/gateslot/config.go:241-259`).

**F3**
- Severity: NIT
- Class: design
- Location: `internal/gatecli/farm.go:99-104`
- Summary: At listener start an empty or whitespace-only hub file is read as the template. The verb then refuses with "`gate.farm.enabled` is false" and a way forward that sets a key the file may in fact hold, where it should say the file is empty or being written.
- Evidence: `farm.go:99-104`; the template's farm default is off (the `AReadableFileIsRead` row in `farm_test.go`).

**Tool calls**
1. Read `yamlengine.RemoveKeys` (`internal/yamlengine/layers.go:457-484`): the context did not show what `Unset` writes once a file's last key is removed.
2. Grepped production code for symlinks or `fslink` over config files: the context did not show whether any config layer path can be a symlink, which the focus's symlink case needed.
