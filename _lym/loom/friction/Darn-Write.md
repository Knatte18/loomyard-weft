# Running the C# farm trial from its board entry

The entry let the writer make a throwaway worktree in the sandbox hub with `lym fabric add`, but the verb refuses a task session there, and so does `lym fabric remove`.
The trial waited for the orch to make the worktree.

The entry also asked for the time spent sending and the packages sent per gate call.
They stand only in the gate's run records, which a run may not read, and no verb reports them, so the report lacks both.
