# Benching whole-tree tier2 on the farm

The task's Method asked the darn writer to run `lym gate test --tier 2 --host farm ./...` three times,
but the gate refuses a run agent's tier2 call that names no package, so the Method could not run as written.
The parent replaced it with reading other runs' records, which cost a wait of more than eleven hours for a single qualifying run.
A task that asks for whole-tree tmux-tier calls from a run agent would be better caught when the entry is scoped.

The research follow-up note's prescribed slug, the task slug with `-decisions`, is 35 characters and the board refuses slugs over 32,
so the note went under `farm-tier2-throttle-decisions`.
