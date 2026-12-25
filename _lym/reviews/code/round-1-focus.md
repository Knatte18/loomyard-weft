---
round: 1
focus:
  - "internal/hubgeom/autonomyset.go InheritAutonomy, with readAutonomyState and TaskSettingChain: trace every place that can hold the beam's own level (tracked beam.yaml, local or machine layer, the board entry's run_settings). Settle whether a click to inherit can leave the beam not inherited while switchAutonomy still says it is, since the state read back after the write is returned without an Inherited() check."
  - "internal/hubgeom/autonomy.go readAutonomyState: settle whether From and Inherited() are right for every source LookupWithSource can return, including a place with an empty Name, the template default, a beam's own board entry, a place that is not a beam and the prime read by its own name."
  - "Does a level stay absent once removed? Settle whether config reconcile, `lym config` load or write, hub reconcile or any pair-making path writes `autonomy` back into a beam's beam.yaml from the template or the parent's records, both after `--unset` and for a new beam."
  - "internal/loomcli/pawlwiring.go writeNewBeamSettings: settle whether every way a beam is made under another beam reaches it and leaves the beam at inherit, including a level held in the forked local file and a level set in the unmarked pair before the first mark."
  - "hubgeom.SetAutonomy now writes when the asked level equals an inherited one. Walk each caller, among them the hub view switch in internal/viewcli/header.go, and settle that the prime's behaviour is unchanged and that no caller relied on the earlier no-write."
  - "The record says only the operator sets the level. Settle whether removing it, through `beam autonomy-set inherit` or `config beam --unset autonomy`, is refused to agents by the same guards as setting it."
  - "internal/reedengine/bar.go and panebin.go: settle that the next-value expansion and the bracketed label hold in every bar state (prime, beam own off and on, beam inherited off and on, a state line from an older binary), that the click survives tmux format expansion on both shells, and that any click-range or bar-width handling accounts for the two extra characters."
  - "Compare the text that describes the toggle and the read (internal/beamcli/autonomytoggle.go and autonomytable.go help, doc.go files of beamcli and hubgeom, docs/overview.md, any other doc or glossary naming the click or `lym beam autonomy`) with what the code now does."
  - "Do the changed tests cover the new behaviour: InheritAutonomy's refusals and its local-file case, the From and Inherited values the record asks `lym beam autonomy` to report, and the post-click message naming level and source worktree?"
---

Seed pass over the committed diff (two commits: the three-value toggle, then re-recorded tmux session scenarios). The entries mark where the change's risk sits. None of them is a finding.
