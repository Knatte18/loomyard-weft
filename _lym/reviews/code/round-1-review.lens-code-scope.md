```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's Goal points and checked that every point is built.

**Decisions** (the board entry's `## Goal` → `## Change` points; the record has no `Added after Discussion` entries and no `## Rulings`):
- G1: add `lym peer slots <name> <count>`, which changes an approved peer's slot cap and keeps its hubs and link.
- G2: it asks for a yes at a terminal and shows the old and new cap, the pool and the thread count.
- G3: `--yes` answers that question and is taken only outside every strand and tent.
- G4: under a strand or in a tent it refuses as `approve` does, `--yes` or not.
- G5: `approve`'s no-terminal refusal names `lym peer slots` when the peer is already approved and only the cap differs.
- G6: document the verb with the peer verbs.

**Per change:**
- C1, `peerengine.SetSlots` (`lymnet/peerengine/record.go:541-567`) and its policy-file test row (`peerengine_test.go:888-896`, subtest renamed): **G1.** It is the record write that keeps hubs, ports, key and mode.
- C2, the `runSlots` verb (`internal/peercli/slots.go`), the cobra `slots` command, `yesFlag` and the help Long (`cli.go:41-44, 309-339`): **G1, G2, G3, G4.**
  - `refuseGrant` runs first, whatever `yes` is: G4.
  - The confirm text shows the old and new cap, the pool before and after, and the threads: G2.
  - `--yes` skips the question and the terminal check: G3.
- C3, `slotsOnlyWayForward` added to the no-terminal refusal (`approve.go:96, 188-236`), plus its doc-comment line: **G5.**
- C4, `poolNote` pulled out of `approvedResult`, with the way-forward text changed from `lym peer approve <machine> --slots <n>` to `lym peer slots <machine> <n>` (`verbs.go:313-330`): **forced by C2.**
  - `runSlots` needs the same pool note (its result carries `pool_note`), so the shared helper is the edit C2 forces.
  - Pointing the lowering advice at the dedicated verb is the consequence G1 makes natural. It widens nothing.
- C5, docs:
  - `docs/gate-farm.md` peer-approval and "Parallel settings" sections, the `docs/overview.md` peercli line, the `internal/peercli/doc.go` verb list and its slots and Granting-verbs paragraphs: **G6**, plus docs that C2 and C3 make stale.
  - The `lymnet/peerengine/doc.go` line: **forced by C1.**
  - The `pattern/PATTERN-peer-join.md` bullet and "Held by" line: **forced by C2.** The background's rule names `approve` as the sole yes path, and this new granting path needs stating there.
- C6, tests in `internal/peercli/cli_test.go`: the strand and tent rows for slots (lines 243-244) and the slots flow subtest (lines 649-721): **tests forced by G1–G5.**

**Per decision:**
- G1: C1, C2
- G2: C2
- G3: C2
- G4: C2, C6 rows
- G5: C3
- G6: C5

**Findings:** none. Every change traces to a Goal point or is an edit a traced change forces, and every Goal point is built by at least one change. The summary says the `slots` verb was deliberately left out of the shell-guard `peer-grant` row (`internal/shellguard/rows.go:846`). That belongs to the affected-set lens and the handler, not to scope.

Tool calls: none. Created no throwaway repository.
