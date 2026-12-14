---
round: 2
exclude_lenses: []
focus:
  - "D4 and the Constraints in _lym/discussion/decision-record.md: for each shipped language row (go, rust, python, typescript, dotnet), does the record state the programs, the install route and how the farm block's system_packages relate to the machine block, and does each route yield a toolchain the hub accepts? Check against docs/typescript-hub.md (system node under /usr as a farm toolchain), docs/python-hub.md (uv-installed CPython), and internal/farmlisten/provision.go and language.go (the dotnet SDK named by global.json)."
  - "D3 and D4: walk the command route on a fresh machine with empty apt lists and no curl. Are the commands, their non-interactive switches, the shell that runs them, the downloader they need, the order against the apt step and the handling of two programs that share one installer all decided?"
  - "D1 and D3: is one presence rule (PATH or bin_dir) applied before install and at re-check, does each install command's PATH reach programs an earlier run installed, and does a second run in an old shell do nothing twice?"
  - "D1 and D3: apt candidate query, apt-get update, the commands shown before the prompt and the acceptance criteria: do they state the same order, including a floor item whose apt candidate is below its floor?"
  - "D2: does the stated bound of the terminal test match what it keeps out, given the routes to a pty that the shell guard does not refuse and the vendor scripts fetched at run time?"
  - "D1, D5 and D6: on a new machine (no ~/.claude-account<n> directory, no claude program, a hub whose config does not load), which items are checked and what exit code results?"
  - "Constraints: does each fact about apt packages, installer target directories, profile edits, directory variables and DPkg::Lock::Timeout state its observed result and where it is pinned?"
---

The next round's fixes to the install design will be text no reviewer has seen, so no lens is excluded.
