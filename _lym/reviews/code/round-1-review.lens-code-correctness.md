```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the functions and branches the diff changes, traced by reading; I ran no tests.

**List: function or branch, case run, result**

- `startedHub` regex
  - Case: earlier and new text of all three forms, with a valid shortname (`[a-z][a-z0-9]{1,5}`). Correct: it stops at `;`, `"` or CR.
  - Case: a lym path that holds `machine start x`. Correct: the last match, the command, wins.
  - Case: the all-hubs text. Correct: no match, and its file name lacks the hub prefix.
- `Hub.title`
  - Case: unique name, same name, same name in another case. Correct.
  - Case: nil `hubs`. Correct: gives the plain name.
  - Case: two entries with one shortname. The clash is not seen; see C2.
- `Desktop.Add`
  - Case: an earlier `.cmd` launcher becomes `<full name>.cmd`. Correct.
  - Case: a clash starts, then ends. Correct: both launchers are renamed.
  - Case: hub A leaves name X while hub B takes X. Correct: path X stays with B's content.
  - Case: `content` refuses the lym path. Correct: nothing is written.
  - Case: a write fails midway. The error is returned and the old files stay, so a rerun repairs it. Correct.
  - Case: the full name changes only in case. Wrong on Windows; see C1.
  - Case: two hubs share a shortname. Wrong; see C2.
- `removeRenamed`
  - Case: hub absent from `kept`. Correct: its launcher stays.
  - Case: a removal fails. The error is returned and a rerun repairs it. Correct.
  - Case: paths that differ only in case. Correct in not deleting the file just written, but this leads to C1.
- `Desktop.Remove`
  - Case: launcher absent, last hub, others standing. Correct.
  - Case: another hub's launcher is unreadable. Wrong; see C3.
- `Desktop.Shortnames`
  - Case: no launchers. Correct: nil.
  - Case: two files for one hub. Correct: compacted.
  - Case: one unreadable file. See C3.
- `hubLaunchers`
  - Case: a file gone between list and read. Correct: skipped.
  - Case: a file that starts no hub. Correct: skipped.
  - Case: permission denied. See C3.
- `hubPath`
  - Case: each form. Correct.
- `HubName`
  - Case: GitHub origin, no origin, refused origin. Correct as documented.
- `launcherHubs`
  - Case: empty record. Correct: lists the hub itself.
  - Case: own hub in the record. Correct: no duplicate.
  - Case: state directory or record read fails. Correct: the error is returned.
  - Case: own path recorded under another spelling. Harmless: same shortname and name, so the same path.
- `addLauncher`
  - Case: `Hubs` fails. Correct: a warning, and the launcher is left alone, as the change description says.
  - Case: empty shortname. Correct: returns before `Hubs` is called.
- `runStart` and `keepLauncher`
  - Case: no desktop. Correct: `hubs` is nil and unused.
  - Case: one named hub. Correct: `hubs` still comes from every live hub.
  - Case: a gone hub. Correct: it is not in `live`, so it causes no clash and is removed afterwards.

**Findings**

**C1. LOW, design. `internal/desktoplauncher/desktoplauncher.go:118` (`Add`)**
- Summary: on a filesystem that ignores case, a full name that changes only in case leaves the `.cmd` launcher under its old file name, and that file name is what the desktop shows.
- Trace: `lym-hub-Loomyard.cmd` stands and the name becomes `loomyard`. `write` opens the existing file, which keeps its old spelling. `removeRenamed` then skips it through `EqualFold`. The `rem` line is new and the visible name is old, on every later start too.
- The same happens when a shortname-named file differs from the full name only in case, such as `lym-hub-ly.cmd` for a repository `LY`.
- No second launcher is left on such a filesystem.
- Evidence: `desktoplauncher.go:118-122` (write loop), `:127-146` (`removeRenamed`), `write` using `os.WriteFile`.

**C2. LOW, design. `internal/desktoplauncher/desktoplauncher.go:103-117` (`Add`)**
- Summary: when two live hubs read the same shortname but have different full names, `.cmd` launchers double and alternate between starts.
- `hubregistry` treats a shared shortname as a reachable state, with its own `ErrSharedShortname`.
- Trace: `hubs = [{ly, a}, {ly, b}]`. `contents` holds both `lym-hub-a.cmd` and `lym-hub-b.cmd`, but `kept["ly"]` holds only the second.
  - First `Add`: both files are written and neither is removed, since neither stood before.
  - Second `Add`: both are rewritten, then `a` is removed.
  - Third `Add`: both stand again.
- On freedesktop both map to one file, titled by whichever hub comes last. In `launcherHubs` that is the other hub, not the dobby's own.
- `title` also ignores a clash between equal shortnames.
- Severity is low because `lym machine start ly` refuses in that state anyway.
- Evidence: `desktoplauncher.go:103-117`, `:56-58`; `hubregistry.go` `Live` returns both entries, and `Lookup` refuses them.

**C3. LOW, design. `internal/desktoplauncher/desktoplauncher.go:205-207` (`hubLaunchers`)**
- Summary: one unreadable file named `lym-hub-*` with the form's extension now stops `Add`, `Remove` and `Shortnames` for every hub.
- Trace: `lym-hub-x.desktop` is mode 0000. `ReadFile` gives a permission error, and `hubLaunchers` returns it.
  - `Add("ly")` writes nothing, `Remove("ly")` removes nothing, and `removeGoneLaunchers` removes none.
- Before the diff, `Shortnames` read only file names, so such a file affected at most its own hub.
- The error is reported as a warning naming the path, so it is not swallowed.
- Evidence: `desktoplauncher.go:205-207`; callers at `:91-94`, `:158-161`, `:181-184`; `machinecli/start.go` `removeGoneLaunchers`.

**Tool calls**
- `internal/agentname/agentname.go:95-135`: the shortname grammar, which the regex trace needed and my context named but did not show.
