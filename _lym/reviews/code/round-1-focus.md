---
round: 1
focus:
  - "internal/areaengine/grants.go, config.go and template.yaml: can a hub's area.yaml add a grant by name without restating the defaults, and what do a name collision, a malformed or unknown grant, and a missing path do to the ruleset?"
  - "Grant breadth in grants.go, ruleset.go and template.yaml: does any shipped or expanded entry reach more than the record names, in particular private keys under ~/.ssh (globs, symlinks), /dev/tty rights, and the creel socket grant against approved hubs only?"
  - "PATH and LYM_* handling in env.go, geometry.go and the area rc file: is PATH built from the execute rows, are variables kept by a list of names, and which variable that lym inside relies on is now dropped?"
  - "start.go and reedengine/windowsize.go, spawnargv.go: do the first pane and every later one use the area-owned rc file without reading host dot files, with correct quoting, a non-bash shell handled, and HISTFILE under the hub's area directory? Is the machine id written on the host before the area starts, with its failure handled?"
  - "configarea.go and init.go: does the area switch write keep the hub's file sparse without losing the hub's own settings or grants, and does it change what an existing area.yaml means to another binary?"
  - "Scope against the amended entry: is the one broad tmux-tier test present (an area pane opens with no denied read, and a hub-added grant takes effect), is default 4 absent with no placeholder, and do docs/area-contract.md and the two pattern/ entries match the code?"
  - "_lym/landing/summary.md and the commit messages: check the claims, the Root-Cause trailer, the Merge danger call, and any test assertion loosened in ruleset_test.go, env_test.go or windowsize_test.go."
---
