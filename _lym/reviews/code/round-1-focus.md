---
round: 1
focus:
  - "internal/desktoplauncher/desktoplauncher.go Add, hubPath and removeRenamed, the `.cmd` forms: what file name stands on disk after a rename that changes only the case of the full name, and after two hubs' full names start or stop differing only in case? Settle it for a filesystem that ignores case, against the record's demand that the file name carry the full name and that no second launcher is left."
  - "desktoplauncher.go Add and Remove with their callers in internal/dobbyengine/launcher.go and internal/machinecli/start.go: follow each way the set of live hubs changes (a hub appears, goes, or loses its launcher) and settle whether every standing launcher ends with the title and file name the record asks for, at the dobby start or `lym machine start` it names."
  - "internal/hubregistry/repository.go HubName and its uses in battencli/catchup.go launcherHubs and machinecli/start.go: can the two paths, or two runs of one path, name the same hub differently (a failed origin read, a moved or duplicated record, the hub's own path compared by string), and what happens to the launchers then?"
  - "desktoplauncher.go title and content: the full name can come from a directory name. Which characters can it hold, and is each safe in a `.cmd` file name, a `rem` line and a `.desktop` Name= key?"
  - "desktoplauncher.go hubLaunchers and startedHub: is the hub read correctly from every launcher form, including ones written before this change and files under the hub prefix that are unreadable or not launchers? Check how a read error affects Add, Remove, Shortnames and the removal of gone hubs' launchers."
  - "Text that still says a hub's launcher is named or titled by the shortname: search docs, doc.go files, help pages and comments beyond the diff's hunks for what the diff makes stale. Also check that commits 778c2d047 and 17821962a leave the machine start help page and package doc saying what they should."
  - "Tests: do desktoplauncher, battencli, dobbyengine and machinecli tests cover the dobby-start and `machine start` paths that pass more than one hub, and was the changed battencli integration test (beamflow_integration_test.go) run in its tier?"
---

The focus follows the record's asks: full names in titles and `.cmd` file names, disambiguation between live hubs, renaming with no operator step, no doubled launcher, and gone hubs still cleaned up.
