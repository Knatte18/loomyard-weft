---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/treepack.go#WorktreeChanges
    summary: The delta lists changes with git diff against the tree, which hides worktree bytes that differ from the blob (autocrlf, clean/smudge filters, assume-unchanged, skip-worktree), so the farm gets blob bytes where the whole-tree tar sent the worktree's.
    fix: "In `WorktreeChanges` (internal/gitrepo/treepack.go), list changes against the worktree's raw bytes instead of git's own judgement. Read the tree's entries with `git ls-tree -r -z <tree>` (mode, blob, path) through `runChecked`. Hash each path the worktree holds as a regular file with `git hash-object --no-filters --stdin-paths` through `runCheckedStdin`, and Lstat it for its kind and executable bit. A path goes to `changed` when its raw hash, its kind (file or symlink) or its executable bit differs from the tree entry. It goes to `removed` when the worktree lacks it, whatever the index flags say. Keep the `ls-files --others --exclude-standard` listing for untracked files, and keep leaving submodule (gitlink) entries out. Add rows to `TestWorktreeChangesAndWriteFilesTar` (internal/gitrepo/treepack_integration_test.go) for an assume-unchanged file edited in the worktree, which must be listed as changed, and a skip-worktree file absent from the worktree, which must be listed as removed. Unverified: how long the hashing takes on this repository's worktree."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/doc.go:663
    summary: The gatecli package doc still says a farm run's budget re-run takes the tier's slots on this machine because the farm lease ends with the run, which the diff made false.
    fix: "In internal/gatecli/doc.go:663, replace the line with one that says a farm run's budget re-run runs on the farm under the attempt's own lease, as a follow-up run, so it adds no slot holder on either machine."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/doc.go:415
    summary: The gatecli package doc still says pair writes the wildcard host with a free port, and that the farm is told every address of this machine. It does not mention --listen or that a listener bound to one address is the farm's one candidate.
    fix: "In internal/gatecli/doc.go:414-415, say that pair keeps the host `--listen` names, or else the written host, and the wildcard host only when neither names one. Say that on a taken port it writes that host with a free port. In internal/gatecli/doc.go:466, say that a listener on the wildcard host has the farm dial this machine's host name and every non-loopback address of its up interfaces, and that a listener on one address gives the farm that address as its one candidate."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farmrun_integration_linux_test.go:668
    summary: No test pins that a run laid out from the base tree, its removals and the changed files gives the farm the caller's worktree, since TestFarmRunSeesTheWorktree passes even when Delta fails and the whole tree travels, and it deletes no committed file.
    fix: "In `TestFarmRunSeesTheWorktree` (internal/gatecli/farmrun_integration_linux_test.go:668), delete a committed file from the prime's worktree before the run and assert that the farm's tree lacks it. Also assert that the run took the base-tree path, for example that the farm's tree store for the hub lists a held tree (the `held` file under the RAM root's `trees/<hub>` directory) after the run. Unverified: whether the farm rig exposes the farm's RAM root path to the test; if it does not, assert the path another way the rig allows, such as a second run whose request carries a non-empty `BaseTree`."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:58
    summary: The change description calls the door two-way, but the diff changes the farm protocol (version 6, new RunRequest and LeaseAnswer fields), a format another binary (lymfarm) reads.
    fix: "In _lym/landing/summary.md, change the line `**Door:** two-way` to `**Door:** one-way`."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/connection.go#endRun
    summary: When emptying the run directory after a run fails, the failure is only logged and the lease is kept, so a follow-up run starts in a directory that may hold the earlier run's files or lack its work directories.
    fix: "Change `runSession.release` (internal/farmserve/runsession.go) from `func()` to `func(emptied bool)`. In `run`'s deferred function, pass whether `s.dir.empty()` returned nil. Give `connection.endRun` (internal/farmserve/connection.go) an `emptied bool` parameter, and treat `!emptied` as `over`, so the directory is removed and the slots released. Pass it through from the `release` closure in `startRun`. Update the `release` closures that the runsession tests build to the new signature."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/treestore.go#checkOut
    summary: A hub's tree store that is broken, such as one whose git init or a pack was cut short, fails every base-tree run with no result, and nothing recovers it, since a start's sweep keeps the stores.
    fix: "In `treeStore` (internal/farmserve/treestore.go), count the checkouts in progress under `mu`. When `TakePack` or `CheckOutTree` fails in `checkOut`, take `mu`. If no other checkout is in progress, remove the store's directory with `os.RemoveAll(s.dir)`, so the next run makes it anew. Otherwise remove only its `held` list (lymdirs.FarmTreeListName), so grants name no tree until a later run lists one again."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmattempt.go:339
    summary: The caller sends a pack of any size, but the farm refuses one over maxPackBytes, so a tree whose pack passes 1 GiB gets no verdict on every farm run instead of travelling whole.
    fix: "Move `maxPackBytes` from internal/farmserve/treestore.go to internal/farmwire as an exported `MaxPackBytes`, beside `MaxFrameBytes`, and use it in `treeStore.checkOut`. In `runFarmAttempt` (internal/gatecli/farmattempt.go), before the frame-cap check, reset `delta` to `treeDelta{}` and clear `BaseTree`, `PackBytes` and `Removed` when `len(delta.pack) > farmwire.MaxPackBytes`, as the frame-cap fallback does."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go#rerunOnFarm
    summary: The budget re-run reuses the first grant's answer, so it resends the modules the first run already sent and packs against a held-tree list that lacks the base tree the first run just stored. That often sends the whole tree again over the slow link.
    fix: "Add a field to `tierResult` (internal/gatecli) that holds the base tree a farm attempt sent, set in `runFarmAttempt` from `delta.base` when the run finished. In `rerunOnFarm` (internal/gatecli/farmroute.go), wrap `lease` in a small `farmLease` whose `Answer()` returns the first answer with `MissingModules` nil and that base tree first in `Trees`, and pass the wrapper to `runFarmAttempt`. Have `rerunOnFarm` take the first attempt's result, or its base tree, from `runFarm`."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmlisten/socket.go:2
    summary: Three file headers still describe one run per lease, though the diff makes a lease carry its runs one after another.
    fix: "Reword the file headers in internal/farmlisten/socket.go:1-2 (\"each connection carries one lease and its run\"), internal/farmlisten/relay.go:1 (\"one run's relay ... from the lease to the run's end\") and internal/gateslot/farmlease.go:1 (\"a lease of slots on the farm and the run under it\") so each names a lease and the runs under it."
  - id: F11
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/pair.go:188
    summary: A bracketed IPv6 host such as --listen [fd7a::1] passes the port check, is bracketed twice by net.JoinHostPort and fails to bind, and the refusal sends the operator to bring up a network.
    fix: "In `runFarmPair` (internal/gatecli/pair.go), before the port check on `listenHost`, strip one pair of enclosing brackets: when `listenHost` starts with `[` and ends with `]`, set it to the text between them (`strings` is already imported)."
---

### [MEDIUM] The delta hides worktree bytes git judges unchanged

**Location:** internal/gitrepo/treepack.go#WorktreeChanges

**Issue:** `WorktreeChanges` runs `git diff --name-status <tree> --`, which compares the tree with the worktree through the index's flags and the repository's conversions. The farm then checks raw blobs out with `checkout-index` in a store that has no filter or autocrlf config, and lays only the listed files over them. A file that differs from its blob only through `core.autocrlf` or a clean/smudge filter is not listed, so the farm runs on the blob bytes. So is an assume-unchanged file edited in the worktree. A skip-worktree file missing from the worktree is not listed as removed, so the farm holds a file the caller lacks. `WriteWorktreeTar` sent the worktree's bytes in every one of these cases. The code-correctness fork confirmed the three git cases in a throwaway repository. A run on the farm can therefore judge code other than the caller's.

### [MEDIUM] The gatecli doc still puts a farm run's budget re-run on this machine

**Location:** internal/gatecli/doc.go:663

**Issue:** The line reads "A farm run's budget re-run takes the tier's slots on this machine, since the farm lease ends with the run." `runFarm` now calls `checkBudget` with `rerunOnFarm` before `release()` (internal/gatecli/farmroute.go:208, 228-236).

### [MEDIUM] The gatecli doc misdescribes the listen address pick and the farm's candidates

**Location:** internal/gatecli/doc.go:415

**Issue:** Lines 414-415 say pair writes the wildcard host with a free port, and line 466 says the farm is told every address of this machine. `pickListenAddress` now keeps the asked or written host (internal/gatecli/pair.go:603-625). `farmCandidates` gives a listener on one host as the one candidate (internal/gatecli/farm.go:238-246).

### [MEDIUM] No test pins the base-tree layout end to end

**Location:** internal/gatecli/farmrun_integration_linux_test.go:668

**Issue:** `runFarmAttempt` falls back to the whole tree and only logs it when `Delta` fails (internal/gatecli/farmattempt.go:331-335). The end-to-end worktree test therefore passes whichever way the tree travelled. It never deletes a committed file, so the `Removed` paths never reach `layOutFromStore`. A delta path that silently stopped working, or that dropped removals, would ship wrong trees to the farm with no test failing.

### [MEDIUM] The change description calls a protocol change a two-way door

**Location:** _lym/landing/summary.md:58

**Issue:** The rubric makes a `two-way` call a finding when the diff changes a format another binary reads. The diff moves `farmwire.ProtocolVersion` to 6 and adds `LeaseAnswer.Trees`, `RunRequest.BaseTree`, `PackBytes` and `Removed`, which the farm's `lymfarm` reads. It also changes the lease's lifetime on the wire. The blast radius `farm` covers what the diff can break.

### [LOW] A failed empty of the run directory keeps the lease for a follow-up run

**Location:** internal/farmserve/connection.go#endRun

**Issue:** `runSession.run` logs a failed `s.dir.empty()` and calls `release`, and `endRun` keeps the lease's directory and slots whatever happened. `empty` returns before `makeWorkDirs` when a removal fails, so the follow-up run may find stale tree files or no `tmp` and `tree` directories.

### [LOW] A broken tree store is never recovered

**Location:** internal/farmserve/treestore.go#checkOut

**Issue:** `open` takes any store with a `.git` entry as ready, and `checkOut` returns errors from `TakePack` and `CheckOutTree` without touching the store. The sweep at a server start keeps the stores (internal/farmserve/ramroot.go:243). A store left broken, for instance by a server killed during its `git init`, therefore fails every base-tree run of its hub until a trim happens to remove it. Each such run gets no verdict and reruns on the caller's machine.

### [LOW] The caller ignores the farm's pack bound

**Location:** internal/gatecli/farmattempt.go:339

**Issue:** `treeStore.checkOut` refuses a pack over `maxPackBytes` (1 GiB), and that bound lives only on the farm. `runFarmAttempt` falls back to the whole tree for the frame cap but not for the pack bound. A tree whose pack passes it gets no verdict on the farm every time.

### [LOW] The budget re-run resends what the first run already sent

**Location:** internal/gatecli/farmroute.go#rerunOnFarm

**Issue:** The re-run's `runFarmAttempt` reads `lease.Answer()`, the first grant's answer. Its `MissingModules` are sent again, and its `Trees` lack the base tree the first run just stored. For a hub's first run, the re-run sends the whole tree's pack a second time, the cost on a slow network that the task set out to cut.

### [LOW] File headers still say one run per lease

**Location:** internal/farmlisten/socket.go:2

**Issue:** The headers of internal/farmlisten/socket.go, internal/farmlisten/relay.go and internal/gateslot/farmlease.go describe one lease and its one run. The type docs and `farmlisten/doc.go` now say a lease carries its runs one after another.

### [NIT] A bracketed IPv6 --listen host fails with a misleading refusal

**Location:** internal/gatecli/pair.go:188

**Issue:** `net.SplitHostPort("[fd7a::1]")` fails, so the port check passes the host on, and `net.JoinHostPort` wraps it in a second pair of brackets before the bind. The refusal's way forward names a network or another address, not the brackets.

## Rejected

- code-scope's LOW `decision` finding that a tree store and changed-file transfer replace the goal's "clone per hub ... base commit and the diff on top": PATTERN-gate-farm says that of the caller's files only the tree travels, and a clone fed commits would carry history to the farm. The constraint wins over the goal's mechanism wording, and the change meets the goal's stated aim of cutting a run from megabytes to kilobytes.

## Focus departures

- "Tree store integrity ... the server's git configuration, and shallow, partial-clone or SHA-256 callers": the review reasoned these from the code rather than driving them. A SHA-256 caller falls back to the whole tree, since `HeadTree` reads through go-git and `PresentTrees` takes only 40-character names. A shallow clone reads its tree as a full one does. The effect of a partial-clone caller's lazy fetch during `rev-list --objects`, and of the farm server's own global git config on `checkout-index`, was not checked in a repository.
