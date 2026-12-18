---
round: 1
focus:
  - "Root-run code in the rendered peer setup and Windows scripts (lymnet/peerengine setup.go, windowssetup.go): does any step run or source something the farm user can write as root; does the keys-mode check precede every sshd change; does the logon task run anything in the distribution as root; how are interpolated paths, names and hub patterns quoted in shell and PowerShell."
  - "Script behaviour carried over from internal/gatecli/farmssh.go and the old setup script: which steps, guards and failure reporting of the deleted render code and its deleted tests were dropped or changed without the record or plan asking for it, and which lost their test."
  - "Parked ports (peerengine record.go, setuprecord.go): does every path that frees, parks or pins a port follow D8's boot rule, including a key change, a narrowing approval, a peer revoked then approved again, earlier builds' entries and unreadable or missing boot or setup records."
  - "Policy writers (peerengine policy.go, farmserve peerservice.go, start.go): can SyncPolicy from the peer service or lym peer start overlap a revoke, approve or serve and leave the policy behind or ahead of the record; do the keys mode and the forward recheck read the right policy and fail in the direction D8 asks."
  - "Start and restart (farmserve units.go, unitstarts.go, peercli start.go, machinecli start.go): can a second server or peer service run beside one already serving; do unit restart policies, exit statuses, lingering, a missing user bus and a WSL login without the usual environment behave as D10 and D11 say; does a re-run or a strand run ever change a recorded mode, port or serve off."
  - "Root steps lacking (peerengine start.go, peercli notes, gatecli lacking lines): for each case D9 names for a rerun (new revision, changed port, missing package), do lym peer start and the verbs name the right step, and does the printed way forward actually clear the condition."
  - "Way forwards and docs after the change: search for messages, comments, package docs, docs/ pages and PATTERN backgrounds that still describe the old setup script, authorized_keys writes or per-approval reruns, or that name a command which does not do what the line says."
  - "Commit messages against the plan: where the diff departs from a card (files touched beyond its lists, behaviour or tests differing from its intent), is the departure recorded and justified; do the new tests still check what their names and the acceptance criteria claim."
---

Seed for round 1, taken from the decision record and the plan; the diff itself was only sized (file list and commit log), not reviewed.
The entries lean towards what runs as root or as sshd's keys command, the port-parking rule and the code moved out of `gatecli` and `machinecli`.
