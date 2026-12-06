---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/areacli/show.go#describeSession
    summary: "show, a host verb outside the area, now reads <hub>/<task>-weft/.lym-anchor through lymcwd.NamedWorktree with os.ReadFile, following links, breaking areacli's read-nothing-under-the-hub invariant and its own new doc line"
    fix: "In describeSession replace `lymcwd.NamedWorktree(hubPath, task)` with `lymcwd.NamedWorktreeThrough(hubPath, task, func(string) ([]byte, error) { return nil, fs.ErrNotExist })` and add the `io/fs` import, so the Location is built by lymcwd with no read under the hub. anchorRelOrRoot reads fs.ErrNotExist as an absent marker and answers \".\", and neither Location.WorktreePath nor fabricengine.RecordsWorktree reads AnchorRel, so the printed paths are unchanged. This keeps the doc.go claim \"show reads nothing in the hub for it\" true; reading the anchor through areaengine.OpenRegularBeneath, as slackcli's readBeneath does, would also close the hole but would make that doc line false."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/areacli/area_test.go#TestArea
    summary: No test would fail if area show read a file under the hub through a link, the host-versus-area boundary F1 breaks
    fix: "In TestArea's area show step, before running `area show --task <name>`, plant a symbolic link at `<hub>/<name>-weft/.lym-anchor` pointing to a file outside the hub whose content is a distinctive string, and assert the verb exits 0 and its output does not contain that string. Unverified: that TestArea's fixture can create that path and run show with --task in its current tier; I read only the test's show assertions through the fork's report, not its fixture. Unverified too: that the test fails against the current NamedWorktree call, which it should, since ValidateAnchorRel quotes the raw content in its error."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: docs/area-contract.md:16
    summary: "The page says the contract is computed from the same ruleset the area applies, but show recomputes it from the area file and machine as they stand now, while a running area keeps the rules its supervisor started with"
    fix: "Reword docs/area-contract.md line 16 to say the contract is computed by the same code that builds the area's ruleset, from the area file and the machine as they stand when the command runs, and that a running area keeps the ruleset it started with until it is stopped and started again. Make the same point in one sentence of showCmd's Long text in internal/areacli/show.go."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/area-contract.md:63
    summary: "The Sockets bullet says a process connects only to the supervisor's socket, the message-socket folder and the area file's sockets, but a narrowed session's contract also lists the hub's farm directory, granted only once it exists"
    fix: "In docs/area-contract.md's Sockets bullet under Outside, add that a task's session may also connect in the hub's farm folder, once that folder exists. The contract output names the folder whether or not it exists, so say that too, in the Per session section or the same bullet."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/areacli/show.go#describeSession
    summary: "--task accepts a records sibling or the Bolt checkout's directory name and prints a narrowed session contract that no session of that directory gets, with a records path that names no worktree"
    fix: "After building the Location in describeSession, call `fabricengine.RequireWarpWorktree(location)` and, on its error, return `fmt.Errorf(\"area: --%s %q names no task worktree: %w; way forward: name a task worktree by its directory name, such as the task's slug\", taskFlag, task, err)`. Skip the check for the taskStandIn name. Unverified: whether RequireWarpWorktree also refuses the prime's directory; I read only its weft-suffix branch and its doc comment, which names the weft sibling and the Bolt checkout."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/areaengine/contract_test.go#TestContractOf
    summary: TestContractOf is a new top-level test that rebuilds TestRuleset's fixture of geometryOfHub and the same area file, where a subtest of TestRuleset over the ruleset it already computes would hold it
    fix: "Move TestContractOf's body into internal/areaengine/ruleset_test.go as a subtest of TestRuleset, named ContractOf, calling areaengine.ContractOf on the rules TestRuleset already computes, keep its literal expectations and the HostExitsAreEveryVerbOpenInside check, and delete contract_test.go. Unverified: that TestRuleset's area file literal is exactly the one contract_test.go builds; adjust the expected lists to TestRuleset's file if it differs."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: docs/area-contract.md:33
    summary: "\"refuses to start when a write grant would reach the home folder\" reads as refusing any grant under home, but the check refuses a grant on or above the home folder, and the hub itself usually lies under home"
    fix: "In docs/area-contract.md change \"when a write grant would reach the home folder\" to \"when a write grant would cover the whole home folder, being the home folder itself or a folder above it\"."
---

### [BLOCKING] area show reads a file under the hub, following links

**Location:** `internal/areacli/show.go#describeSession`

**Issue:** Commit c43c00caa replaced `filepath.Join(hubPath, task)` with `lymcwd.NamedWorktree(hubPath, task)`.
`NamedWorktree` calls `NamedWorktreeThrough(hubPath, name, os.ReadFile)` (`internal/lymcwd/lymcwd.go:101-103`), which reads `<hub>/<task>-weft/.lym-anchor` (`internal/lymcwd/anchor.go:181-183`), following symbolic links, and it does so even without `--task`, for the `<task>` stand-in.
show runs on the host, outside the area, and `internal/areacli/doc.go:6-7` says every verb but init reads nothing under the hub but the area switch, opened with no link followed; the diff's own new line there says "show reads nothing in the hub for it".
A process inside the area can write anywhere under the hub, so it can make that path a link to any host file, whose content `ValidateAnchorRel` then quotes back in show's error (`anchor.go:58-66`), or a FIFO, on which show blocks for good.
The read buys nothing: the Location's `AnchorRel` feeds neither `WorktreePath` (`lymcwd.go:58-60`) nor `fabricengine.RecordsWorktree` (`fabric.go:106-107`).

### [MEDIUM] No test pins that area show reads nothing through a link under the hub

**Location:** `internal/areacli/area_test.go#TestArea`

**Issue:** The boundary between a host verb and what processes inside the area write guards against host file disclosure and a hung verb.
`TestArea` runs `area show` without `--task` and without a planted link, so the F1 regression passed it.

### [LOW] The contract is the ruleset as it would be built now, not the one a running area enforces

**Location:** `docs/area-contract.md:16`

**Issue:** `describeArea` computes `areaengine.Ruleset(geom, file)` from the current area file and machine.
A running area enforces its supervisor's `cfg.Rules`, fixed at start, which the `rules` verb answers and the session verb narrows below.
After an edit to the area file, the printed contract and the enforced one differ until a restart, while the page says the two are the same ruleset.
The derivation itself, by the same function and with no hand-kept list, meets the board entry, so the wording is what needs fixing.

### [LOW] The doc's socket list omits the farm directory a session may connect in

**Location:** `docs/area-contract.md:63`

**Issue:** `SessionRuleset` grants connecting in the farm directory, and `describeSession` always names it, though `sessionPlaces` grants it only once it exists.
The page's "only to" list leaves it out, so `contract.session.outside.connect` shows a path the page says is not there.

### [LOW] --task accepts directories no narrowed session runs in

**Location:** `internal/areacli/show.go#describeSession`

**Issue:** The check refuses only `.`, `..`, a `/` or a NUL.
A records sibling such as `foo-weft` or the Bolt checkout's name passes, and show prints a narrowed contract for it, with a records path of `foo-weft-weft`, though no session there narrows that way.

### [LOW] TestContractOf repeats TestRuleset's fixture as a new top-level test

**Location:** `internal/areaengine/contract_test.go#TestContractOf`

**Issue:** The test builds the same geometry and area file as `TestRuleset` and adds a second top-level test, where the repository keeps few broad tests.
Its literal expectations are sound; only its placement is at issue.

### [LOW] The home-folder refusal is worded wider than the check

**Location:** `docs/area-contract.md:33`

**Issue:** `CheckWrites` refuses a write grant on or above `$HOME`, not one under it; the hub's own write grant normally lies under home.
A reader new to lym, whom the page addresses, would read "reach the home folder" as covering any folder inside it.

## Rejected

- A `--task` naming a worktree that does not exist prints a contract without error: show reads nothing in the hub by design, so it cannot tell, and the contract it prints is the one such a worktree's session would get.
- The two `fix:` commits carry no `Root-Cause:` trailer: the board entry asks for no bug fix, so the rubric requires none.
- The host exits, network and signals texts are hand-kept beside the ruleset: they are not part of the Landlock ruleset, `TestContractOf` holds the host-exit table to the served verbs, and each text matches the supervisor's verb it names (`capmemory_linux.go`, `hostexits.go`, `slackrelay.go`, `attach_linux.go`, `restrict_linux.go:134`, `restrict_filter_linux.go:23`).
- Merge danger `two-way`, blast radius `area`: the diff adds an output key no Go code reads and a flag, and changes no record format, config meaning or enforcement.
