```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal lens: checking the reviewer proposals the fixer carried out as written (F2 as a one-time approval, F7, F8/F13, F9, F10, F11, F12, F16).

1. MEDIUM. Changed text: D3's carry-over ("Until then a hub paired with Septim today runs on its own machine… the two approvals and the rerun of Septim's setup script"), together with D9's new line ("with no such hub the operator installs it by hand").
   Summary: making the carry-over a one-time approval (F2's second option) stops every Neve hub that runs on Septim today, and nothing in the record gets Septim to the point where it can approve.
   Evidence: Septim's side of the approval is `lym peer approve` run by its operator. D2's Bound says `offer` and `approve` refuse on a machine that trusts no release key. The new D9 line says the operator's own `lym` on a farm-user machine with no hub of its own is installed by hand. So on a farm-only Septim, all of Neve's farm runs move back to Neve until someone installs and trusts an operator `lym` there. No step, way forward or criterion names that install, and the amended Q10 still gives "no config change" as its rationale. The D1/D3/D4 criterion now pins the local fallback, so it does not catch this regression for the only farm in use.

2. MEDIUM. Changed text: D5 ("A session that names no hub gets the sender's hubs…") together with ("`lym peer link` refuses … unless sshd started it, with `SSH_ORIGINAL_COMMAND` and `SSH_CONNECTION` set").
   Summary: the F13 check refuses the listing session that the F8 fix relies on.
   Evidence: sshd(8) sets `SSH_ORIGINAL_COMMAND` only when the client sent a command. A runner session "that names no hub" sends no command, so the variable is unset and `lym peer link` refuses. The runner then never learns the sender's hubs and holds no session. The listing request needs a command word of its own, or the check has to accept an unset variable when `SSH_CONNECTION` is set.

3. MEDIUM. Changed text: D5 ("The serving machine's setup script authorizes each peer key…; `lym peer approve` and `revoke` on the serving machine rewrite its setup script…") and ("A sender renders no key into a farm machine's setup script any more").
   Summary: moving the setup script to the serving machine (F9's proposal) leaves it without the OS packages each sender hub needs. Today those come only from the sender's record.
   Evidence: `internal/gatecli/farmmachine.go:37`, `Packages maps the path of each hub paired with the farm machine to the OS packages its runs need there`, and `machineSetupPackages` (around line 60) builds the script's package list from that sender-side record. The record says nothing about how a hub's packages reach a script rendered on Septim. A hub that needs a Debian package gets a farm without it, or the two machines render two competing scripts, and the record's "drops every line an earlier setup wrote" does not settle which one wins.

4. LOW. Changed text: D1 ("`approve`, `serve on` and `keep-off` … refuse … in a process whose environment names a lym strand (`LYM_STRAND_NAME`)").
   Summary: an operator who runs a granting verb from a lym pane, including through the `!` prefix, is refused, and the refusal names no way forward. That breaks the `PATTERN-refusal-way-forward` constraint the record declares for D1's refusals.
   Evidence: Constraints says "every refusal D1 to D7 add names its way forward". The new refusal names none, for example "run it from a shell outside any lym session".

No throwaway repositories created.

Tool calls:
- Read `internal/gatecli/farmmachine.go` lines 25–75 to confirm the record's per-hub `Packages` field and its use in the setup script. The context had shown only that file's grep hits for `Key`.
