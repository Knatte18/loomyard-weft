---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:21
    summary: The change description puts the likely title source on the Remote Control session list, but lym names every Remote Control session it starts, so that list would show lym's name and not the launch prompt.
    fix: "In _lym/landing/summary.md, under ## Design decisions, replace the sentence that opens 'The title the operator saw most likely came from a Claude Code screen' with two sentences. The first: lym names every Remote Control session it starts, the orch through `--remote-control` with the `orch.remote_control_name` template when `orch.remote_control` is on (internal/shuttleengine/claudeengine/command.go buildLaunchCmd and buildResumeCmd, internal/orchcli/remotecontrol.go launchRemoteControlName), and any agent through the RC button's typed `/remote-control <name>` (internal/shuttleengine/claudeengine/session.go RemoteControlSequence). The second: where the title came from is not known, and a Remote Control session turned on outside lym, which lym does not name, is one place it may have come from. Change no other line."
---

### [MEDIUM] The summary's Remote Control explanation ignores that lym names Remote Control sessions
**Location:** `_lym/landing/summary.md:21`
**Issue:** The Design decisions bullet says the title most likely came from a Claude Code screen that does not read the session's recorded name, such as the Remote Control session list.
lym sets that list's name itself.
`buildLaunchCmd` and `buildResumeCmd` add `--remote-control <name>` whenever `spec.RemoteControlName` is non-empty (`internal/shuttleengine/claudeengine/command.go:395-396`, `:707-708`).
`orchSpec` fills that field for every orch launch and resume, the account-switch resume included (`internal/orchcli/start.go:245`, `:864-866`, `:938`).
The value comes from `launchRemoteControlName` whenever `orch.remote_control` is on and the engine supports remote control (`internal/orchcli/remotecontrol.go`).
Its default template is `{machine}::{name}`, for example `neve::ly:orch` (`internal/orchengine/template.yaml:12`).
The RC button names an agent's session too, by typing `/remote-control <name>` (`internal/shuttleengine/claudeengine/session.go:455-457`).
So a Remote Control session that lym started would show lym's name in that list, not the skill-load prompt.
The explanation holds only for a Remote Control session turned on outside lym, and the description does not say so.
The decision record's ruling not to change code still stands; this finding concerns only the description's account of where the title came from.

## Rejected

- Empty diff against the "Change no code" ruling: not a defect. The range `b9333ae2..HEAD` holds no commits, and `git status --porcelain` is clean, so no tracked file changed and nothing is left uncommitted outside `_lym/`.
- Account-switch resume dropping `--name`: not a defect. `lym claude account set` reaches `orchcli.StartAccountMove` (`internal/claudecli/placeaccount.go:58`), then `moveAccount`, `renewOrchAccount`, `relaunchStrand`, `launchOrch` and `resumeOrch`. That path builds its line through `buildLaunchCmd` with resume set (`internal/shuttleengine/claudeengine/claudeengine.go:403`), which passes `--name` from `LYM_STRAND_NAME` (`command.go:382`). `ResumeCmd` comes from `buildResumeCmd`, which carries `--name` too (`command.go:694`). `NameOverride: orchStrandName` gives reed a name, and `nameExports` exports it (`internal/reedengine/panebin.go:45-48`).
- Code claims in the Findings section: they hold against the tree. The three builders carry `--name` (`command.go:382`, `:429`, `:694`), `panebin.go` exports `LYM_STRAND_NAME` whenever a name is formed, and the watchdog types the provider's rename text into a pane whose recorded title differs from the strand name (`namerepair.go:194-218`, `sessionname.go:57`).
- Merge danger `two-way` / `none`: fits an empty diff, which changes no record format or setting, deletes nothing and pushes nothing.
