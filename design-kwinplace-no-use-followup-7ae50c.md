# Prove the kwinplace session-bus back channel live

`kwinplace-no-use-followup-7ae50c` · Note · enhancement, reed

Run `lym gate test --tier 3 ./internal/kwinplace -- -run TestContract_TheRealKWinAnswersAsRecorded` on a Plasma 6 Wayland desktop, ideally the domain-user machine whose UID lands its messages in the system journal (issue #445), to confirm KWin's callDBus reaches the exported org.loomyard.KWinPlace.Report method. The run kwinplace-no-user-journal landed the back channel unproven live, since no run agent can drive a live KWin session.

The arbiter of run kwinplace-no-user-journal left this work outside the run when it ruled finding F3 of round 1 at Code-Bouncer: Accept the gap; the change lands without a live tier-3 run, relying on the journal fallback the decision record keeps for exactly this reason.
