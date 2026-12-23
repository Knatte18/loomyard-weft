```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the board entry's goal points, and each goal point back to the changes.

The record has no `Added after Discussion` entries and no rulings, so the goal points are the only decisions.

**Decisions**
- G1: the title shows the repository's name without the owner.
- G2: live hubs that share a name also carry the shortname.
- G3: the `.cmd` file name carries the full name.
- G4: the launcher still runs `lym machine start <shortname>`.
- G5: the all-hubs and account titles stay as they are.
- G6: a standing launcher is renamed with no operator step at the next dobby start or `lym machine start`, none is doubled, and a gone hub's launcher is still removed.

**Changes and what each traces to**

| Change | Traces to |
|---|---|
| `hubregistry.HubName` | G1. Its fallback to the directory name is forced, since every launcher needs a name. |
| `desktoplauncher.Hub` and `title`, including the comparison that ignores case | G1 and G2. G3 forces the case rule, since Windows file names ignore case. |
| `hubPath` named by title for `.cmd`, by shortname for `.desktop` | G3 |
| `startedHub`, `hubLaunchers`, and the rewritten `Shortnames` and `Remove` | G6, and the entry's `## Where` note on `Shortnames` |
| `Add` over all live hubs, rewriting the standing ones, and `removeRenamed` | G2 and G6. Rewriting the other hubs' launchers is needed for "each title" to carry the shortname. |
| `Launcher.Hubs`, `addLauncher`'s read of it, and `battencli.launcherHubs` | G2 and G6 at the dobby start. Leaving the launcher alone when the record is unreadable is forced by the new read. |
| `startSession.hubs`, and `keepLauncher` passing it | G2 and G6 at `lym machine start` |
| `startVerb` constant | Forced: the writer and the reader of the command now share it. |
| Docs: `docs/overview.md`, and `doc.go` of desktoplauncher, dobbyengine and machinecli | Forced by G1 to G3 |
| Tests in desktoplauncher, dobbyengine, machinecli, hubregistry and battencli | Forced by the signature and behaviour changes |
| Commits 778c2d047 and 17821962a | Forced. They only settle this diff's own doc text, and `cli.go` has no net change. |

**Decisions and what builds them**
- G1: `HubName`, `title`.
- G2: `title`, `Add`, and the two hub lists.
- G3: `hubPath`, except for the case in finding 1.
- G4: `Add` still passes `startVerb` and the shortname to `content`.
- G5: the title "start every hub" and `AddAccount` are unchanged.
- G6: `hubLaunchers`, `Add`, `removeRenamed`. `removeGoneLaunchers` is unchanged and works through the new `Shortnames`.

No change is untraced, and no decision is unbuilt.

**Findings**

1. **LOW, class `scope`**, `internal/desktoplauncher/desktoplauncher.go#removeRenamed`
   - **Summary:** G3 and G6 are not met when a `.cmd` launcher's old and new names differ only in case, such as shortname `quarry` and repository `Quarry`.
   - **On a filesystem that ignores case:** `write` opens the existing file, which keeps its old name, so the desktop still shows `lym-hub-quarry`.
   - **On a case-sensitive directory:** both files stand, because `removeRenamed` treats the old path as in use. That is a second launcher for the same hub.
   - **Evidence:** the `strings.EqualFold(path, launcher.path)` check in `removeRenamed`, and `os.WriteFile` with no rename in `write`, both in `internal/desktoplauncher/desktoplauncher.go`. I reasoned this from the code and did not run it on Windows.

Tool calls: none. No throwaway repository was created.
