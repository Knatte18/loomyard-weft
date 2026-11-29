---
round: 1
focus:
  - "D2, D3, D5, D7, D8 (the support log says pairing, discovery, self-update and provisioning had no lens review): trace trust from the pasted shortcut to a running root server. What do the bootstrap request and the binary fetch prove in each direction, what does an observer or a host answering a candidate name learn or inject before D5's handshake, and do the stated bounds cover that?"
  - "D2, D3, D4, D6, D7, D13, D14: settle the model for more than one hub or caller. Check that token ownership (per hub, per machine file, per pairing), the machine-layer listen address against one listener per hub, how a second pairing reaches a server started by one shortcut run once, and the sharing of slots, cache, update limit and queue are each decided and agree with one another and with the parent decision in support-log turn 4."
  - "D7, D8, D1: walk first start, self-update, reboot of Septim and a failed update end to end. Is every state decided, including a fetched or updated binary that cannot start, what `--probe` checks, an update waiting on active runs, and the step that installs `lymfarm` beside `lym`?"
  - "D8, D9, D11, D13, Auto-mode assumptions, Open risks: which facts about Septim's WSL2, apt, a copied GOROOT, name resolution, user namespaces and ambient capabilities, tmpfs size against the free-space floor and cache bound, and core dumps does the design rest on? For each, is the observed result recorded with its pin, or is it left to be found out later?"
  - "Goal and D10, D11, D13: test the claim that nothing of the code leaves Septim's WSL2 against what the code enforces. Consider writes outside the redirected paths, channels a network namespace does not cover (unix sockets, WSL interop, mounted Windows drives), what the run user can read of other runs, tokens and caches, and which bounds rest only on the operator doc."
  - "D10, D12: is a tree with no commit and only git-listed files enough for the machinery moved to the farm? Settle what the stray-file check, prebuilt `lym`, config and hub env reads, symlinks, ignored files a tier needs and path rewriting see there compared with a local attempt."
  - "D12, D14, D15, D17: follow one tier call through queue moves, grant, disconnect, drain, busy answer, cancel and rerun. Is there a state with two runs, none, a lost verdict, a false red or a held slot, and do the chooser's inputs exist for a caller to read at the time it needs them?"
  - "Acceptance criteria against D1 to D21: can each named test run at the tier stated, in particular those needing a root server, a separate run user, package installation or namespaces, and does each new verb, flag, request, guard and limit have a stated bound and a criterion naming its test intent, figure or doc statement?"
---

Seed pass: no round has been judged.
The entries put weight on the decisions written after the lens review and on the facts about Septim that the design rests on.
