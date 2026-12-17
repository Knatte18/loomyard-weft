---
round: 1
focus:
  - "Trace one forwarded git write of a shim session end to end (internal/gitshim, internal/gitshimcli, the broker client, the creel daemon, the broker's host git): does any step still require tenting on, tenting.Inside(), a daemon the dobby starts only at on (internal/beamcli/dobbyprime.go, creelcli HubTenting), or an identity or pane binding that only a tented launch records?"
  - "Which code took the presence of LYM_WORKTREE, LYM_CODE_STORE or LYM_GIT_SHIM_DIR, or a wrapped pane line, to mean the session is tented, and what does each do in a shim session that has them without tenter? Include the callers of tenting.Unwrap, fabricengine's records routes, tenting.InCodeStore, the claude engine's PATH prepend and lym's own git or code runs that inherit the shim on PATH."
  - "Do fabric and other lym verbs run by a shim session, which tenting.Inside() reads as untented, still behave correctly when the git they call resolves to the shim first on PATH?"
  - "Follow every transition among off, shim and on for a running session (internal/shuttleengine/tentingrestart.go, revival, relaunch, reviveLine, the run record's Tented and OutsideTenter): does each leave the session with the wrap the switch asks for, including a refused host git check on the way from on to shim, and a run its Spec keeps outside tenter on each launch path, Open included?"
  - "Does Unwrap read back exactly what ShimLine and Line write, for every env value and exit tail, and can a tenter start now be mistaken for a shim line or the reverse, for instance by its first word?"
  - "Which statements outside the diff still describe the switch as two values or three states, or say that the shim exists only inside a tent: docs/overview.md on reed's bar and tenting states, pattern/ files, package docs, config and command help?"
---

Seed pass. The entries come from a read of the commits and the non-test diff. None is a verdict.

The goal asks for two things at `shim`: the git shim on PATH, and git writes sent through the broker.
The diff sets up the environment for both, while the broker's side is largely unchanged, so the first three entries ask whether the rest of the path accepts a session that has the shim and no tent.
