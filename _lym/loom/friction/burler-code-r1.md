# Fixing the round 1 code review of the inject sender prefix

Finding F3's `fix` said to keep `orchClient` because it refuses a process in no orch's pane.
It checks only the strand name's form; the pane was checked by the daemon on the log call the same `fix` removed.
The fixer applied it without reading that far, and only the self-check's proposal lens caught the lost refusal.
The fake strand client never modelled the refusal, so every test stayed green.
