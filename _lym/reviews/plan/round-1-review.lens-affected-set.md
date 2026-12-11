```yaml
lens: affected-set
outcome: reported
```

Lens: affected-set. For each change a card makes, I list what reads it and which card covers that.

**Per change: the set found, and the cards that cover it**

- **Card 1, `unknownVerbText` in `daemon.dispatch`.**
  - Readers: `internal/creelengine/server_test.go:882`, which checks that the answer contains "unknown verb", and `internal/creelengine/outbound_test.go:156`, which builds the literal text.
  - The wording stays the same, so card 1 covers the whole set.
- **Card 2, members moved from `run.go` and `wait.go` to new files.**
  - Readers: `completionSignalScannedFiles` (`completionsignal_enforcement_test.go:35`, which lists `wait.go`) and `waiting_test.go`, which calls the shell-nudge members by name.
  - The moved members return no verdict and keep their names, so card 2 covers the set.
- **Card 2, the ratchet entries for `run.go` and `wait.go`.**
  - Reader: `cmd/lym/filelength_test.go:27`. Card 2 covers it.
- **Card 5, `strandRig.reed` widened to an interface.**
  - No gatecli test reads `rig.reed`. Card 5 covers the set.
- **Card 5, the new verb `lym shuttle join`.**
  - Readers: three places in `docs/overview.md` list the shuttle verbs: `:751` (the shuttle feature entry, `run|open|agent|manifest|state|await|await-forks`), `:810` (await-forks detail) and `:2683` (the same verb list again).
  - Card 11 updates only "the shuttle feature entry", so `:2683` is missed.
- **Card 9, the tented branch in `orchroute.Live`.**
  - Readers: `creelcli` `seam.live`, `orchcli.OrchLive` → `loomcli/decision.go:1788` and `parentreview.go:321` (which card 9 names), and `orchcli/notify.go:60-219`.
  - The beamcli dobby readers run on the host.
  - The behaviour change is inside `Live` itself, so every reader gets it. Card 9 covers the set.
- **Card 9, the `post --parent` refusal moved into `orchroute.ParentOf` with its text unchanged.**
  - Reader: the caller that gets the refusal. Inside a tent the daemon now sends it back to a tented caller.
  - Its way forward is "post to a strand by name, as lym reed list lists them" (`internal/creelcli/parentreceiver.go:38`), and card 10 refuses `lym reed list` inside a tent.
  - No card covers this.
- **Card 10, `lym reed list` / `status` / `remove` and `lym orch status` refused inside a tent.**
  - Readers: every text that sends a tented agent to those verbs:
    - the orch stencil `_bolt/_lym/stencils/orch/orch-template-role.md:98` and `:245` ("`lym reed list` lists the strands"); the orch runs tented, as card 10 itself states;
    - `internal/loomcli/rownotice.go:108`, a notice to the orch ("once lym reed list shows its strand");
    - `internal/creelcli/parentreceiver.go:38`;
    - `internal/creelengine/doc.go:414`;
    - `internal/orchcli/distill.go:27` and `refresh.go:75`, help text naming "lym orch status".
  - Card 10 rewrites only the `doc.go` files of reedcli, areacli and orchcli, so it covers none of these readers.

**Findings**

1. **MEDIUM · consistency · card 10 (`_lym/plan/10-tented-reed-verb-refusals.md`).**
   Card 10 refuses `lym reed list`, `lym reed status` and `lym orch status` inside a tent, but no card updates the texts that tell tented agents to run them.
   Those texts are:
   - the orch stencil: `_bolt/_lym/stencils/orch/orch-template-role.md:98` and `:245`;
   - the row notice to the orch: `internal/loomcli/rownotice.go:108`;
   - the `post --parent` refusal's way forward, which card 9 moves into `ParentOf` with its text unchanged: `internal/creelcli/parentreceiver.go:38`;
   - `internal/creelengine/doc.go:414`;
   - the orch verb help text: `internal/orchcli/distill.go:27` and `refresh.go:75`.

   After the change, a tented orch following its stencil, or a tented caller following the refusal, is sent to a verb that refuses.
   This runs against the spirit of `PATTERN-refusal-way-forward`.
   Fix: card 10, or card 9 for the refusal text, names these readers and rewords each one to the broker-backed path, or names the host shell.

2. **NIT · consistency · card 11 (`_lym/plan/11-broker-docs-pattern-tmux.md`).**
   `docs/overview.md:2683` repeats the shuttle verb list `run|open|agent|manifest|state|await|await-forks`. Card 11 adds `join` only to the shuttle feature entry (`:751`), so the list at `:2683` stays incomplete.

Tool calls:
1. Searched for test readers of `run.go`/`wait.go` and the shell-nudge members, readers of `strandRig.reed`, and callers of `orchroute.Live`. The manifest had none of these.
2. Found the callers of `OrchLive`, and the stencils and code texts that name `lym reed list`/`status`/`lym orch status`. These are the readers of card 10's refusals.
3. Read the matching lines of those refusal and notice texts.
4. Grepped the orch stencil for the reed and orch verbs card 10 refuses.
5. Searched for verb inventories that list `await-forks` (docs and tests) to find readers of card 5's new verb.
6. Read `internal/shuttlecli/resolve_verbs_test.go` to see whether it pins the shuttle verb set. It does not.

I created no throwaway repositories.
