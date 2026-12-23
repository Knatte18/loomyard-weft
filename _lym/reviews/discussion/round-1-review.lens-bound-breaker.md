```yaml
lens: bound-breaker
outcome: reported
```

Task: as the bound-breaker lens, attack every bound, guard and claim the record states.

**Claims attacked**

- D2, the board guard refuses a run's agent once the strand name is set: held (`taskguard.go`, `checkTaskCreation`).
- D4, 64 subagents and lead limits counted under the lock: held.
- D4/D8, the worker's transcript is the whole of its work: broken (F1).
- D5/D12, spot-check numbers are Guard keys and approval bounds the settings: broken (F4).
- D7/PATTERN, a file has one worker at a time: broken by `settle` on a live worker (F3) and by repair blocks (F6).
- D8, every assistant message has the block's model and effort: broken (F7).
- D8, the skill check can be met in every spawning session: broken for the coordinator (F8).
- D9, peak context as a sum of usage fields: held.
- D10.1, every file was read: broken (F2).
- D10.3, foreign writes are caught: broken (F2, F5).
- D10.4, the formatter touches only the block's files: broken for Rust (F9).
- D10 Bound, only the worker's own uncommitted changes are discarded: held for the restore itself; broken by the formatter (F9).
- D11, no new module, and cgo is allowed: held. The grammars are in `go.mod` as indirect requirements, and `nocgo_test.go` bars only `import "C"` in lym's own files.
- D11, the compared-as-code table covers what tools read: broken (F10).
- D11, the doc proof covers links: broken for inbound anchors (F11).
- D13 Bound, `redo` never undoes a parent change: held.
- D14 Bound, a false `--green` costs nothing more: held. Finalize's gate judges the result.
- D15, a dead process proves a dead worker: held.
- D15, the lead resumes on another account: broken (F12).
- D15, a continuation keeps the attempt's output file: broken (F13).
- D15, records main holds only config and `shed` files: not settled. My listing resolved to the board branch.
- D16, merging "through the merge that `lym fabric merge-in` uses" gives one merge commit naming the reopened blocks: broken (F14).
- D16 Bound, `refresh` discards nothing of the parent's: held.
- D17, the pass is bound to `HEAD`: held at the verb.
- D18, an unchanged block is never a finding: broken for moved code (F15).
- D19, only qualified forms are flagged, and a package's own names are exempt: broken (F16).

**Findings**

**F1. BLOCKING, design, D8/D10.** A worker can spawn its own subagent, and nothing checks that one.
- D4 itself puts workers at the first nesting level of three. A Sonnet worker hands half its files to a nested agent that loads no skill and runs at another effort.
- `settle` reads only the transcript found by the claim token. It finds the right model, effort and skills, and commits the nested agent's text.
- This recreates the "502 workers without skills" failure and breaks "every single one".
- Fix: deny the Agent tool inside workers, or have `settle` reject a block whose worker spawned an agent.
- Evidence: `internal/shuttleengine/claudeengine/audit.go`, `subagentMeta.ParentAgentID` (nested spawns are recorded) and `case "Agent"`; decision-record D4, D8.

**F2. BLOCKING, design, D10 checks 1 and 3.** "Every file was read" and "the worker wrote only…" have no stated source, and shell access defeats both.
- In this worktree's subagent transcripts, tool use was 153 Bash calls against 1 Read. A worker that reads with `cat` or `sed -n` fails completeness if only Read calls count.
- A write by `gofmt -w`, `mv`, `rm` or a rename tool leaves no Write or Edit call:
  - Outside the block, it becomes an "unexplained" dirty file that stops the area.
  - Inside another live block's file in the code campaign, it is committed under that block.
- `language.rename_tools` in rename blocks are shell commands by design.
- Fix: state which calls count as a read and a write, how a shell write is treated, and the remaining bound.
- Evidence: `audit.go`, `auditForkTranscript` (write paths come from Write, Edit and NotebookEdit only; Bash is kept as raw text); `languages.yaml`, python `rename_tools`.

**F3. MEDIUM, design, D10.** `settle` has no guard against a worker that is still running.
- A spawner, or the worker itself, runs `lym rewrite settle <block>` mid-turn. Completeness fails, the files go back to `HEAD`, and the block is pending again.
- `next` then hands the block to a second worker while the first is still editing. That is two editors in one file, and the first worker's work is lost.
- D15 only covers a claim whose process is gone. The git guard covers git commands, not lym verbs.
- Fix: refuse, without rejecting, while the transcript shows no turn end and the holding process lives.
- Evidence: decision-record D10 ("When a worker ends, its spawner runs…"), D15.

**F4. BLOCKING, design, D5/D12/D13/Constraints.** `lym rewrite set` can hollow the only replacement for Code-Review, with no stated bound.
- The Constraints make the spot-check numbers Guard keys, closed to the local layer and `run_settings`. D5 then lets `set` change them in the running rewrite.
- D12's list of changes that lapse an approval leaves them out. A coordinator can set the error limit to 100 after approval, and every area passes.
- D5 also says a task's `run_settings` can change the defaults, which contradicts the Guard classification for these keys.
- Fix: make a change to these keys lapse the approval, and state the bound on `set`.
- Evidence: decision-record D5, D12 (last Decision paragraph), Constraints on `PATTERN-config-layers`; `pattern/PATTERN-config-layers.md`, Categories, Guard.

**F5. MEDIUM, design, D10.** A foreign write is missed when the offender settles first.
- Worker A writes to file F, which live block B holds. A settles and is rejected, and F is left alone because "a claim does" hold it. A's claim is now gone.
- B settles. Check 3 looks for writes by "no other **live** claim's worker", finds none, and commits A's edit under B. In the code campaign no proof catches it.
- This contradicts "that block is rejected at its own settle".
- Fix: have A's settle mark block B as tainted.
- Evidence: decision-record D10, check 3 against the paragraph "A write outside the block's bounds…".

**F6. MEDIUM, design, D13/D7.** Repair blocks bypass the claim rules.
- `repair` "prints the Agent call" itself, so `next`'s claim checks do not run. The block "may write the files it names in any area".
- Area 1's repair can name a file that a live worker in area 2 holds.
- Only rename blocks are said to run with nothing else claimed. The declared PATTERN entry says "one claim per file".
- Fix: state that `repair` takes a claim under the same lock and rules, and refuses when a file is held.
- Evidence: decision-record D13 (repair paragraph), D7, D14.

**F7. MEDIUM, design, D8.** "Every assistant message" rejects a worker that met one API error.
- Recent loomyard subagent transcripts on this machine hold 3 assistant entries with model `<synthetic>`, no `effort` and `isApiErrorMessage: true`.
- A worker that retries and finishes correctly still fails both checks. Under 120 parallel workers such errors are likely, and two rejections make a block stuck.
- Fix: exempt entries flagged as API errors, and record that observed shape.
- Evidence: my tally over `~/.claude-account1/projects/*loomyard*/**/subagents/*.jsonl`; decision-record D8, first two bullets.

**F8. MEDIUM, design, D8/D5/D12.** Pilot workers can be made unable to load their skills.
- A plugin is on only in a session that preloads one of its skills. The coordinator starts with the `sampler` role's list plus the language skills, before any rewrite setting exists.
- The operator sets a kind's skills to include one from another plugin. Leads preload it, but the coordinator's session lacks the plugin, so every pilot and repair worker fails the check.
- `start` checks only the role's own skills.
- Fix: have `start` and `set` refuse a skill whose plugin the coordinator lacks, and name the way forward.
- Evidence: `internal/shuttleengine/claudeengine/scope.go:92-109`; `internal/samplerengine/spec.go`, `Skills: in.LanguageSkills`.

**F9. MEDIUM, design, D10 check 4.** The formatter can rewrite files other live workers are editing.
- `rustfmt` given `lib.rs` follows its `mod` declarations and rewrites those files too. `sourceformat`'s own step puts such files back, but it "runs only on a clean worktree".
- With concurrent workers the other files are dirty. Leaving them changes another block's file, and restoring them to `HEAD` destroys that worker's edits.
- Fix: state how the formatter is confined to the block's files, for example by formatting a copy.
- Evidence: `internal/sourceformat/doc.go`, "The format step".

**F10. MEDIUM, design, D11.** The compared-as-code table misses comments that run or steer tools.
- Python docstrings holding `>>>` doctests are executable, exactly like the Rust doc code blocks the table does list.
- TypeScript misses docblock pragmas such as `@vitest-environment` and `@jsx`, bundler comments such as `/* @vite-ignore */`, and coverage pragmas such as `/* c8 ignore */`.
- The Python row's "and similar tool comments" is open-ended, so neither an implementer nor a test can tell when it is complete.
- The Bound names only code that reads its own docstrings at run time.
- Fix: close each row's list, add these forms, and state the remainder as the bound.
- Evidence: decision-record D11 table and Bound. The tool forms are from general knowledge, not from a file I read.

**F11. MEDIUM, design, D11 doc proof.** The proof does not see links into the rewritten doc.
- A worker renames a heading. All of its own relative links resolve and the proof passes, while another file's `overview.md#documentation-lifecycle` is now broken.
- This tree holds about 22 links with a file and an anchor in `docs/`, `pattern/` and `README.md`.
- A doc that already holds a broken link would be rejected for a fault it did not cause.
- Fix: require that anchors other docs use survive, and judge only links that resolved before.
- Evidence: `docs/code-comment-conventions.md`, the link in its opening block; decision-record D11.

**F12. MEDIUM, design, D15.** "Resumes the same session, also on another account" does not hold for a recorded run.
- `resumeConfigDir` lets the run directory's account record decide: "the resume stays on that account". A lead stopped by account 1's usage limit resumes on account 1.
- The record cites no evidence and does not say how the account changes.
- Fix: state the mechanism, such as resuming without the run directory or an explicit account move, and pin it.
- Evidence: `internal/shuttleengine/claudeengine/resume.go`, `resumeConfigDir`.

**F13. LOW, design, D15.** A lead that finished while the coordinator was down cannot be continued.
- The lead wrote its closing report and one block was rejected later. `lead <area>` continues the same attempt, so the output file has the same name.
- `lym shuttle run`, whose runner `lead` uses, refuses a run whose output file already exists.
- Fix: say what `lead` does when the attempt's report exists.
- Evidence: `internal/shuttlecli/run.go`, Long text ("The run is refused when one already exists at its start"); decision-record D15.

**F14. MEDIUM, design, D16.** The named merge path cannot produce the described merge commit.
- `MergeIn` takes only a source, and a clean merge commits at once. It has no message, trailer or stop before the commit.
- D16 needs the parent's version of every changed file, "conflicted or not", inside a merge commit that names the reopened blocks.
- With today's path that takes a second commit. A crash between the two leaves mixed file versions whose blocks still read as settled under D15.
- Fix: state that `refresh` needs a merge held before its commit, or define the two-commit form and its recovery.
- Evidence: `internal/fabricengine/merge.go:57-60`; `lym fabric merge-in --help` (only a conflict leaves the pair mid-merge).

**F15. MEDIUM, design, D18.** An ordinary file split triggers the long-block finding.
- The lint compares a file with its own base text only. Moving a function with an unchanged 20-line docstring into a new file gives an empty base, so the block is new and the gate blocks.
- `PATTERN-file-length` pushes agents towards exactly such splits. The record's "or whose text stands unchanged in the base" reads as if this were covered.
- Fix: say that the base is every changed file's base text, or state the refusal as intended.
- Evidence: `internal/commentlint/diff.go`, `readChange`; `lint.go`, `lintChanges` and `findFileFindings`.

**F16. MEDIUM, design, D19.** The rule flags a package's own names and ordinary words.
- *Own verbs:* only the package that builds the program is exempt, so `internal/loomcli/doc.go:351`, which documents its own `lym loom sampler-done`, would be a finding if edited. `internal/gatecli` holds 161 such mentions and `internal/loomcli` 102.
- *Bare names:* a backticked package name is not a qualified form. `internal/shuttlecli/state.go:15` ("builds the `state` subcommand"), `internal/battencli/lock.go:1` and `internal/loomcli/lintpattern.go:2` would be flagged for the packages `state`, `lock` and `pattern`.
- This contradicts the rationale "Only qualified forms can be told from prose without judgment".
- Fix: exempt the package that implements the verb, and drop bare backticked names or limit them to unambiguous ones.

**Tool calls (3)**

1. Tallied model, effort and API-error flags over recent subagent transcripts. My context held only two sampled files.
2. Read `cmd/lym/nocgo_test.go` and searched for backticked package names. The cgo rule and the false-positive cases were not in context.
3. Counted `lym` verb mentions per package and anchored doc links, and tried to list the records main branch. None of these were in context, and the branch listing did not show the records branch.

I created no throwaway repository. The second call wrote one temporary word list under `.scratch/` and removed it in the same command.
