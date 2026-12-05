---
verdict: BLOCKING
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: consistency
    location: internal/reedcli/cli.go:150
    summary: "The reed command word of the attach host form is still declared twice: areacli.HostAttachCommand = \"reed\" (internal/areacli/hostexits.go:28) builds the window's argv, while the reed group cobra parses is the literal Use: \"reed\" at internal/reedcli/cli.go:150, so a rename of the group breaks every area window with nothing to catch it, and hostexits.go's comment that each name is declared once is false"
    fix: "In internal/reedcli/cli.go (package reedcli, which already imports internal/areacli), set the root command's Use at line 150 to areacli.HostAttachCommand in place of the literal \"reed\", and in the pre-run's skip list at line 174 replace cmd.Name() == \"reed\" with cmd.Name() == areacli.HostAttachCommand. Leave the \"reed\" arguments to configengine.KeyName and reedengine.LoadConfig alone: they name the config module, not the command group."
prior:
  - id: F1
    status: open
    answer: "HostAttachVerb and the three flag names are now declared once in areacli and referenced from reedcli, but HostAttachCommand is not referenced by reedcli, whose root keeps Use: \"reed\"; carried as F1."
  - id: F2
    status: resolved
    answer: "environmentWithoutHubPaths splits each value with filepath.SplitList, drops absolute elements under the hub and drops the variable only when none is left; TestEnvironmentWithoutHubPaths and the AREA_PROBE_LIST marker in TestArea pin it."
  - id: F3
    status: resolved
  - id: F4
    status: resolved
    answer: "TestHostWindow pins Konsole's and the placement child's argv for the name a;b=c with the title abc. The placement half needs no test of its own: openHostWindow hands place-window no hub path, its cwd is the state directory, and hostPlacementRequest builds from desktophook.ConfigTemplate and that directory alone, so no hub desktop config is reachable to test against."
  - id: F5
    status: resolved
    answer: "The ide refusal is now driven from a pane in TestArea. The hibernate half is the inside branch of hibernatecli.hibernateMachine (spawn.go), a three-line route to HibernateFromInside, whose verb TestArea drives through the probe with the seccomp check; a missing test of that single branch is no finding under the rubric's test economy, so no dobby rig is asked for."
  - id: F6
    status: resolved
  - id: F7
    status: resolved
    answer: "Checked in a throwaway repository: git rev-parse --verify --quiet <missing full id>^{commit} exits 1, so only a missing commit reads as not held, and other git errors go through wrapGitFailure naming the deploy-clone directory."
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
---

### [BLOCKING] The reed command word is declared twice

**Location:** `internal/reedcli/cli.go:150`

**Issue:** Round 1's F1 asked that every name of the attach host form be declared once and referenced from the other package.
The flags `--hub`, `--hub-key` and `--worktree` and the verb `attach` now are: reedcli's `hubFlag`, `hubKeyFlag`, `worktreeFlag` and the attach command's `Use` take areacli's exported constants.
The command word is not.
`areacli.HostAttachCommand` is `"reed"` and builds Konsole's `-e` argv in `openHostWindow`,
but the reed group's own name, the one cobra parses that argv against, is still the literal `Use: "reed"` in `reedcli.Command`, and the pre-run's skip list compares `cmd.Name() == "reed"`.
The two are separate declarations of one name, against `PATTERN-code-conventions`' named-constant rule, and the comment above the constants in `internal/areacli/hostexits.go` says each is declared once there, which the reed root contradicts.

## Rejected

- Deploy environment (focus 2): each path-list element is judged on its own; host elements survive and hub elements, the hub root itself included, are dropped. No defect.
- `docs/overview.md` (focus 3): the area entry lists `deploy` and `place-window`, the supervisor's `window`, `hibernate` and `deploy` verbs, and the Land row's pending-deploy record. No defect.
- `holdsCommit` and `commitOnDeployBranch` (focus 4): only exit 1 reads as no; other errors carry the deploy-clone way forward. No defect.
- `openHostWindow` (focus 5): a placement child that fails to start is logged, and the verb answers that the window opened. No defect.
