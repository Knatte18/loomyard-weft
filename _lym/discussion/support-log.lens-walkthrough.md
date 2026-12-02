```yaml
lens: walkthrough
outcome: reported
```

**Lens: walkthrough.** I ran each decision's mechanism end to end on one concrete case.

**Findings**

1. **BLOCKING · D8 with D9, the board-write event deadlocks.**
   - **Case:** `lym board upsert` from the orch with `why`.
   - **Walk:** the write section takes the board's write lock (`internal/boardengine/board.go` ~112, `BoltLockPath(boardPath, writeLockFile)`). D9 then writes the event "in the board's write section". D8's append then "takes the board's write lock", the same file `commitDirty` locks (`internal/boardengine/sync.go:71`, same `writeLockFile`).
   - **Why it hangs:** `lock.AcquireWriteLock` calls `flock.New(lockPath).Lock()` on a fresh descriptor every time. A second acquire inside the process that already holds the lock blocks on itself.
   - **End state:** every board write hangs. The purpose, one event per board write, is missed.
   - **Fix:** the record must say that a writer already holding the board lock appends under the held lock, and that only other callers acquire it.

2. **BLOCKING · D6 with D7, seeded notes do not stay the operator's.**
   - **Case:** a hub switches to `full` while the board holds 5 old bug notes that are seeded into the seen set. A new run files one bug note on package X, and one seeded note also carries X.
   - **Walk:**
     - The new note is unseen, so D6 posts a line.
     - D6 says the line lists "every bug note then on the board", seeded ones included.
     - D7 groups by module label, finds a group of two, and merges and releases the seeded note into a task.
     - Also, a seeded note older than `beam.triage_wait_h` meets D6's due rule, which never excludes seeded notes, so it is listed `due` and turned into a task on its own.
   - **End state:** the old backlog becomes tasks. That breaks D6's own "notes from before then stay the operator's" and the matching auto-mode assumption.
   - **Fix:** keep seeded notes in a set apart from the seen set, and leave them out of both the listing and the due rule.

3. **MEDIUM · D10 with D9, Slack posts have no entry, so "waits for the operator" cannot be grouped or checked.**
   - **Case:** the orch posts `[operator] merge ready <slug>: …` to `<shortname>:SLACK`.
   - **Walk:** D9's creel-post event names no entry, and a creel post carries only text. D10 groups by entry and keeps only posts "still open on the board". Its input is one line of free text with no handle or slug field, so the digest would have to parse the slug from the prose.
   - **Fix:** name the source of the entry, either a parse of the `[operator] <kind> <slug>` prefix stated as a rule, or an entry field the poster passes.

4. **MEDIUM · D7, a note with two module labels falls into two groups.**
   - **Case:** note A is labelled `dobby` and `board`, note B `dobby`, note C `board`.
   - **Walk:** grouping "by module label" puts A in both the `dobby` and `board` groups. Both groups have two notes, so A is merged into two kept notes. After the first merge A no longer exists, and the second merge either fails or is applied out of order.
   - **End state:** the rule's outcome is undefined.
   - **Fix:** state how a note with several labels is assigned to one group.

5. **LOW · D6 with D3, a beam at `full` under a root that is not.**
   - **Case:** a beam project at `full`, the root at `true`, and a run under the beam files a bug note.
   - **Walk:** D3's listing runs only when the prime resolves `full`, so D6's first trigger, after an interval's listing, never fires. Only the due trigger does, 24 hours later. The two-note bundling therefore never triggers for that beam.
   - **Fix:** either say triage is root-only, or run the triage pass on its own interval.

6. **LOW · D2 with D4, two notices for one intake.**
   - **Case:** an agent that finishes.
   - **Walk:** the stencil has the agent post its report path to its parent through creel (D2), and the dobby posts `[dobby intake]` with the same outcome (D4).
   - **End state:** the orch gets two notices for one intake. Drop one of them.

**Decisions held, with the case used**

- **D1** — an operator issue with one outsider comment is untrusted, and a selfreport issue under the token is trusted. The purpose is met for this hub, whose origin is the selfreport target.
- **D2** — the operator asks, the orch runs the verb, the agent's listing holds all issues, and a second start is refused while the strand is live. Met, apart from finding 6.
- **D3** — the interval passes with one trusted and one outsider issue open, and the agent starts on the trusted one alone. A re-exec inside the interval lists nothing. Met.
- **D4** — a report without `done` and a timeout produce a notice naming the start time, and the record is cleared after the notice. Met.
- **D5** — the verb-started listing holds an untrusted issue. Its import marks the note, a later label add from the intake strand marks it too, and a merge carries the mark. Met.
- **D6** — broken (finding 2); the beam gap is finding 5.
- **D7** — two `dobby` notes are merged, promoted as darn solid with `depends_on` on the running `dobby` tasks, and released. Met for single-label notes; findings 2 and 4 apply.
- **D8** — machine A prunes and machine B appends, and the replay keeps B's lines and drops A's pruned ones. Met, apart from finding 1.
- **D9** — a config set from `configcli` writes one event, and a run row write adds none. Met for config; findings 1 and 3 cover the board write and the Slack post.
- **D10** — an 8-hour span with a landing and a halt groups by entry from the record and the board. Met, apart from finding 3.
- **D11** — the README rendered under `full` and under `true`. Met.
- **D12** — prose only. Met.

**Tool calls**

- One Bash call: I grepped `writeLockFile` in boardengine and read `lock.AcquireWriteLock`, to confirm the write section and `commitDirty` share one lock file and that a second acquire blocks. My context had `commitDirty` but not the write section's lock or `AcquireWriteLock`.
