```yaml
lens: code-scope
outcome: reported
```

Task: lens `code-scope`, tracing each change in `3ef97536..HEAD` to the goal points and back.

**Decisions.** The record's `## Goal` is the whole answer key; it has no `Added after Discussion` entries.
- G1: settle each mismatch `e779db993` lists (11 bullets plus two other texts). The text follows deliberate code, an accidental break is fixed or filed as a `bug` note, and no rule is widened only to hide a mismatch.
- G2: decide from the code whether each daemon-wakeups backoff exception is one.
- G3: compare peer-join's relay and SSH text with the old version and the code, and restore any lost rule on who a machine admits.
- G4: keep every file within the size cap.
- G5: the change description gives each mismatch, the side chosen and why.

**Changes to decisions**

| # | Change | Traces to |
|---|---|---|
| 1 | `PATTERN-daemon-wakeups.md`: bullets for shuttle's `Wait` and `lym orch watch` | G1 |
| 2 | `PATTERN-daemon-wakeups.md`: load-turn hold, discovery loop and Windows feed kept as exceptions, with bounds | G2 |
| 3 | `PATTERN-config-layers.md`: two cases of direct reads | G1 |
| 4 | `PATTERN-fabric-boundary.md`: `configsync` dropped, `weftnameImportOwners` named | G1 |
| 5 | `internal/lymcwd/enforcement_test.go`: three comments on `configsync` and the import owners | Forced by 4 |
| 6 | `PATTERN-child-processes.md`: `lymnet/farmserve` | G1 |
| 7 | `PATTERN-cli-cobra.md`: `claudecli`, `gatecli`, `helpcli` | G1 |
| 8 | `internal/buildinfo/leaf_enforcement_test.go`: refuses every import | G1 |
| 9 | `internal/buildinfo/doc.go` and both `PATTERN-leaf-packages.md` hunks | Forced by 8 |
| 10 | `PATTERN-lym-files.md`: ignore rule and its older-hub bound | G1 |
| 11 | `cmd/lym/testonlycode_linux_test.go`: temporary entry kind cut | G1 |
| 12 | `PATTERN-reed-panes.md`: display-only options | G1 |
| 13 | `internal/testkit/llmkit/llmkit.go`: package doc | G1 |
| 14 | `internal/loomcli/finalize_queue_bisect_test.go`: comment no longer claims an exception | G1, with board entry `bisect-test-fixer-fake` for the rest |
| 15 | `internal/gatecli/stepsdoc.go`: a guard's tier | G1 (other texts) |
| 16 | `docs/benchmarks/running-tests.md`: failing `git rev-parse` | G1 (other texts) |
| 17 | `PATTERN-peer-join.md`, relay section: two added rules | G3 (see below) |
| 18 | `PATTERN-peer-join.md`, SSH section: the operator-only socket | G3, restored from the old text |
| 19 | `PATTERN-peer-join.md`, discovery, WSL and local-network sections: restored rules | G3 |

No change traces to nothing.

**Decisions to changes**
- G1: changes 1, 3 to 16. Each of the 11 bullets and both other texts has a change. The one accidental break not fixed here, the fake seat engine, is on the board as `bisect-test-fixer-fake`, label `bug`.
- G2: change 2.
- G3: changes 17 to 19.
- G4: every file under `pattern/` is under 10,240 bytes; the largest is 9,945.
- G5: `_lym/landing/summary.md` has a row for each mismatch in both lists and one for the three daemon-wakeups exceptions, each with a side and a reason.

**Findings: none.**

Judged and not raised:
- **Two new relay rules** (change 17). Neither `e779db993` nor the version before it states them. G3 asks for a comparison with the code too, both concern who a machine admits, and the code holds them (`lymnet/peerservice/exchange.go:76-82`, `relay.go:176-195`).
- **Restored rules outside the relay and SSH sections** (change 19). G3 names those two sections, but these are lost rules of the kind it wants back.
- **Old peer-join statements still absent.** These are gate runs going either way over one SSH login, the WSL listening address and status file, and the condition for sending the host's packet. None decides whom a machine admits, so G3 does not ask for them. The old bind and other-user statements are covered by the section's Rule line.
- **The longer no-engine list** (change 7). The list is descriptive, and the old text already gave nine or more command packages the same status. The three packages import no engine of their own name.

I did not check whether the new sentences are true to the code beyond what the trace needed; that belongs to the other lenses.

**Tool calls** (6, all read-only; no throwaway repository created)
1. The decision record, the message of `e779db993` and the change summary: my context held only a paraphrase.
2. The diff of `cmd`, `docs`, `internal` and three PATTERN files: my context held only its file list and one excerpt.
3. The diff of the other six PATTERN files: same reason.
4. `PATTERN-peer-join.md` before `e779db993` and now: needed to tell restored rules from new ones.
5. The board listing and the rubric's scope rule: to confirm the filed entry and the rule's wording, which my context only paraphrased.
6. The engine section of `PATTERN-cli-cobra.md`, old and new, and the three packages' imports: to judge whether change 7 widens a rule.
