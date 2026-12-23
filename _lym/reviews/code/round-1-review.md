---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/desktoplauncher/desktoplauncher.go:118
    summary: "When a .cmd launcher's old and new file names differ only in case, the write keeps the old spelling on a filesystem that ignores case, so the desktop never shows the current full name; on a case-sensitive one both files stay."
    fix: "In `Add`, before the loop that writes `contents`, go through `standing` and the paths in `kept`: when `launcher.path != path && strings.EqualFold(launcher.path, path)`, call `os.Rename(launcher.path, path)` and return a wrapped error if it fails, as `removeIfPresent` words its own. The rename must come before the write, since on a case-sensitive filesystem a later one would put the old content over the new. Keep the `EqualFold` check in `removeRenamed`. Not verified: a case-only rename on a real Windows desktop, or on one reached from WSL. No new test is needed."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/desktoplauncher/desktoplauncher.go:105
    summary: "When two live hubs read the same shortname but have different full names, Add writes a .cmd launcher for each and keeps only the last in kept, so two launchers for one shortname stand after the first Add and again after every second one."
    fix: "In `Add`'s loop over `hubs`, skip a hub whose shortname `kept` already holds: `if _, done := kept[hub.Shortname]; done { continue }`. The first hub listed then names the one launcher, and `removeRenamed` removes any other. `launcherHubs` in internal/battencli/catchup.go lists the dobby's own hub first, so at a dobby start its own name wins. Add to `Add`'s doc comment that the first of several hubs with one shortname names the launcher."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:26
    summary: "The change description says the change's tests were compiled but not run while it was written; they have run and pass on this tree, and the sentence tells how the work was done instead of what is left to check."
    fix: "Delete the line `The tests for this change were compiled but not run while it was written.` and the blank line after it. Keep the rest of `## To check by hand`, which names the Windows desktop check that was not made."
  - id: F4
    severity: NIT
    class: consistency
    origin: handler
    location: internal/machinecli/doc.go:48
    summary: "The added package doc line names a function of another package, which scribe:code-quality forbids in a docstring."
    fix: "Replace `// It shows the hub's full name, which hubregistry.HubName reads.` with `// It shows the name of the hub's repository, without the owner.` Leave the next line and the older lines around it as they are."
  - id: F5
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/battencli/beamflow_integration_test.go:502
    summary: "The subtest LauncherNamesTheHubsBoardDirectoryAndTestShortname now also checks the list of live hubs with their full names, which its name leaves out."
    fix: "Rename the subtest to `LauncherNamesTheHubsBoardDirectoryShortnameAndFullName`. Search the repository for the old name first and update any other mention."
  - id: F6
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/hubregistry/doc.go:18
    summary: "The package doc ends at a hub with no GitHub origin having no repository name, and does not say that the package now names every hub, by its directory in that case."
    fix: "After the line `// A hub with no origin remote, or a non-GitHub one, has no repository name.` add `// The package also answers a name to show for any hub: the repository's name without the owner, or the directory's name when there is none.`, broken over two comment lines at the colon."
---

The diff makes the change the board entry asks for.
Hub launchers show the repository's name, live hubs that share a name also carry the shortname, and a `.cmd` file name carries the same name as the title.
Standing launchers are found by the command they run, so earlier ones are renamed at a dobby start or `lym machine start`, and those of gone hubs are still removed.
The findings are two rare cases in `Add` and four text corrections.

I ran the tests on this tree through the gate.
At tier0, the five changed packages gave 2598 passed, 0 failed and 22 skipped.
At tier1, `internal/battencli` and `internal/hubregistry` gave 1267 passed, 0 failed and 0 skipped.
Nothing was tried on a Windows desktop; the statements about one come from reading the code.

### [LOW] A rename that changes only case keeps the old `.cmd` file name

**Location:** `internal/desktoplauncher/desktoplauncher.go:118`
**Issue:** Take shortname `quarry` and repository `Quarry`, with `lym-hub-quarry.cmd` standing.
`os.WriteFile` on `lym-hub-Quarry.cmd` opens the existing file where case is ignored, and the file keeps its spelling.
`removeRenamed` then leaves it, since the two paths are equal under `EqualFold`.
The `rem` line is current, but the desktop shows the file name, and no later start corrects it.
On a case-sensitive directory both files stay, which is a second launcher for the hub.
The `code-scope` lens reported the same defect.

### [LOW] Two live hubs with one shortname get two `.cmd` launchers

**Location:** `internal/desktoplauncher/desktoplauncher.go:105`
**Issue:** `hubregistry` treats a shared shortname as a state that occurs: `Live` returns both hubs and `Lookup` refuses the shortname.
With hubs `{ly, a}` and `{ly, b}`, `contents` holds both files while `kept["ly"]` holds only the second.
The first `Add` writes both and removes neither.
The next one removes the first file, and the one after writes it again.
On a freedesktop desktop both map to one file, titled by the last hub listed, which at a dobby start is the other hub.
It is LOW because `lym machine start ly` already refuses in this state.

### [LOW] The change description says the tests were not run

**Location:** `_lym/landing/summary.md:26`
**Issue:** The sentence is out of date, since the change's tests pass on this tree in tier0 and tier1.
It also describes how the work was done, which the final-summary spec's content rules exclude.

### [NIT] The machine package doc names another package's function

**Location:** `internal/machinecli/doc.go:48`
**Issue:** The line the diff adds points at `hubregistry.HubName`.
`scribe:code-quality` lets a docstring name no other symbol or package, and older lines nearby that do so are no reason to add one.

### [NIT] A subtest's name leaves out what it now checks

**Location:** `internal/battencli/beamflow_integration_test.go:502`
**Issue:** The diff added the check of `Hubs()` and updated the parent test's doc comment, but not the subtest's name.

### [NIT] The hub registry package doc omits the new name for a hub

**Location:** `internal/hubregistry/doc.go:18`
**Issue:** The doc describes the repository identity only.
A reader looking for the name shown for a hub does not learn that the package gives one, or that it falls back to the directory's name.

## Focus questions

- **`.cmd` names that differ only in case:** a defect for a case-only rename, F1.
  When two hubs' names start or stop differing only in case, `title` counts them as shared and both file names change by more than case, so that part is correct.
- **How the set of live hubs changes:** correct for a hub that appears, goes or loses its launcher.
  A hub left alone with its name keeps the shortname in its title until the next dobby start or `lym machine start`, which is when the entry asks for the change.
- **One hub named differently by the two paths:** both use `HubName`, so they agree.
  A failed origin read gives the directory's name, and the next good read renames the launcher back.
  A hub recorded under another spelling of its path yields the same shortname and name, so nothing doubles.
  Two hubs with one shortname are F2.
- **Characters in a full name:** a GitHub name holds only letters, digits, `-`, `_` and `.`, all safe in the three places.
  A directory name is used only for a hub with no GitHub origin, and `cmdFile` doubles a `%` in the `rem` line.
  I found no realistic hub directory name that breaks a launcher.
- **Reading the hub from a launcher:** correct for both earlier and new text of every form, and a file that starts no hub is ignored.
  The effect of a read error is under `## Rejected`.
- **Text left stale:** none found outside the diff.
  The `lym machine start` help page says nothing of titles and is still true after 778c2d047.
  The package doc keeps the fact, with F4 on its wording.
- **Tests:** `TestAddRemove_KeepTheAllHubsLauncherWhileAnyHubHasOne` covers two hubs in all three forms.
  The dobby start and `machine start` tests each pass one live hub, which is no finding, since the renaming they share is covered there.
  The changed battencli integration test is tier1 and ran in the tier1 run above.

## Rejected

- One unreadable `lym-hub-*` file stops `Add`, `Remove` and `Shortnames` for every hub (`code-correctness` C3): the error names the file and reaches the operator as a warning, and skipping the file could remove the all-hubs launcher while a hub's still stands. The package writes its launchers readable, so nothing in the repository produces this state.
