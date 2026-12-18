# Hold an in-process pass's network calls under a pause

`dobby-pass-pause-gate` · Task · bug, dobby, tender · draft

Depends on: [`dobby-pass-wave-followup-5af1cb`](design-dobby-pass-wave-followup-5af1cb.md), [`dobby-runs-in-process`](design-dobby-runs-in-process.md), [`dobby-catchup-board-ahead`](design-dobby-catchup-board-ahead.md), [`beam-stop-strand-followup-637556`](design-beam-stop-strand-followup-637556.md)

## Seen

With passes running inside the dobby (`dobby-runs-in-process`), the dobby starts in the hub root, so `InstallNetworkGate` installs no gate.
A hub-wide pause, a run's pause, an adopt's Bolt hold and a hibernate refuse a new pass, but a running pass's own git and GitHub calls go on, unmarked as in flight.
A gate on the whole dobby process was tried and backed out: it holds the dobby's catch-up under a hibernate's own pause, which only the hibernate carrier, run after the catch-up, lifts.

## Idea

Carry the pass's slug and context on the call's context, and have `pauserecord.Network` and `Admit` read it before the installed gate's slug,
through the `gitexec`, `githubclient`, `gitrepo` and `fabricengine` callers.
The gate wait ends when the pass's context ends, so a cancel frees a held pass, and the dobby's own loop stays ungated.
