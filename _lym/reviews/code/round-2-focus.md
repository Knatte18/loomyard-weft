---
round: 2
focus:
  - "internal/areacli/hostexits.go and internal/reedcli/areaattach.go: is each name of the reed attach host form (the command and verb words and the --hub, --hub-key and --worktree flags) declared once and referenced from the other package?"
  - "internal/areacli/deploygit.go runDeployCommand: does the environment filter judge each element of a path-list variable such as PATH separately, so no element under the hub root survives and no host element is lost?"
  - "docs/overview.md area entry: does it list the deploy and place-window verbs, the supervisor's window, hibernate and deploy verbs, and describe the Land row's pending-deploy record in place of a skipped deploy?"
  - "internal/areacli/deploygit.go holdsCommit and commitOnDeployBranch: is only a missing object read as not held, with other git errors returned with a way forward naming the deploy-clone directory?"
  - "internal/areacli/hostexits.go openHostWindow: when Konsole started and only the placement child failed to start, does the window verb still answer that the window opened?"
---

Round 1 is the first round, so the focus lists the sites its review changed, for a fresh read of the diff.
