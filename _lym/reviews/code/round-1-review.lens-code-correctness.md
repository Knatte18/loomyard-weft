```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes through a concrete case.

**Functions and branches checked**

- `rustfmtTool`, no rustfmt on PATH: it returns `"", nil, "no rustfmt program is on PATH"`, and `runTool` turns that into the note "rust: … so no rust file was formatted". Correct.
- `rustfmtTool`, rustfmt found and the root `Cargo.toml` names 2021: the command line is `rustfmt --edition 2021 &lt;files&gt;`, run from `request.Root`, so rustup's proxy resolves `rust-toolchain.toml` from the root. Correct.
- `rustfmtTool`, no manifest: it returns `program, nil, ""`, so rustfmt and `rustfmt.toml` choose the edition. Correct as the comment states it.
- `rustfmtTool` with `Format` and `Step.Run`, changed `src/lib.rs` holding `mod parser;` and an unchanged, unformatted `src/parser.rs`: rustfmt also rewrites `src/parser.rs`. `before` holds only the request files, so `Rewritten` is `[src/lib.rs]`. `StageAndCommit` commits that file alone, and `src/parser.rs` stays modified and uncommitted. **Wrong** (F1).
- `manifestEdition`, a virtual workspace with no `[workspace.package]` edition and members at 2021: it returns "", so rustfmt runs with no `--edition` and parses as 2015. A member using `async fn` fails to parse and rustfmt exits non-zero, giving a note and no format. **Wrong for a supported layout** (F2).
- `manifestEdition`, root `[package] edition = "2024"` with a member crate at `edition = "2021"`: the member's files are formatted under 2024 and its style edition, not the 2021 that `cargo fmt` uses, so the step commits churn. **Wrong** (F2).
- `manifestEdition`, the cases its tests cover: `[package]`, single quotes in `[workspace.package]`, `edition.workspace = true`, no edition key, no file. Correct.
- `startInvocationResults`, a nextest tier with no `junitFile`: the temp dir is made, `prepareResults` writes `&lt;dir&gt;/nextest-tool.toml`, and the args are `--tool-config-file=lym:&lt;dir&gt;/nextest-tool.toml --profile=lym-gate &lt;call args&gt;`. Correct.
- `startInvocationResults`, `prepareResults` fails: it logs a warning and runs with no results words. `finish` then reads the missing `gate.xml`, records it as unread and turns exit 0 into 1, so the tier fails. The fail is correct, but the run's message misnames the cause (F3).
- `startInvocationResults`, a caller-set `junitFile` (the red-first checkout): the TOML is written in the caller's directory and `discard` leaves it there. Tiers there run one after another, each rewriting it before its run, so nothing goes wrong. Correct.
- `writeNextestToolConfig`: a relative path, or one holding `'` or `\n`, is an error. An absolute path gives the literal string `path = '&lt;abs&gt;'`, in which Windows backslashes stay literal. Correct.
- `nextestResultsWords` and `nextestToolConfigPath`: the config sits beside the JUnit file, and the words name it and the profile. Correct.
- `nextestOwnedResultsWord` on `--profile ci`, `--profile=ci`, `-P ci`, `-Pci`, `--tool-config-file x:/p` and `--tool-config-file=x:/p`: all refused. `-E test(x)` passes, and so does a bare `--`. Correct.
- `nextestRunner`, exit 4 with a file holding no test: judged 0. Exit 100 with failures: stands. Exit 101 with no file: stays 101 and the message names "a build failure". Correct.
- The farm route: `ResultsFileStaysLocal` and `ResultsFile` give `BarResultsFile` before any `FarmAsked` check, so the words path in `farmattempt.go:325-329`, which skips `prepareResults`, is never reached for nextest. Correct.
- `checkTierCounter`, a nextest tier with no `results`: refused, since the declaration has `Results: ResultsJUnit` and no `ResultsOptional`. Correct.
- `TestNextestJUnitContract`, failed name check: the reader names a failure `&lt;classname&gt;.&lt;name&gt;` (`junit.go:108-111`), and nextest writes classname `suite` and name `tests::fails`, so the suffix `.tests::fails` holds. Correct, though not run here.
- The `TestStartInvocationResults` nextest subtest: `discard` is a no-op because `junitFile` is set, and the config is written in `t.TempDir()`. Correct.

**Findings**

- **F1 — BLOCKING, design**
  - Location: `internal/sourceformat/rustfmt.go:934-944`, with `internal/sourceformat/step.go:88` and `internal/sourceformat/format.go:135-144`.
  - Summary: rustfmt run on a changed `.rs` file also rewrites the out-of-line child modules it declares (`mod x;` → `x.rs` or `x/mod.rs`). `Format` measures only the request files, so the step commits only those. The child rewrite stays uncommitted in the run's worktree, and `putBack` never restores it.
  - Consequences: the step no longer leaves the worktree as it found it, which `step.go:50` promises. Every later format step sees a dirty tree and formats nothing (`step.go:57-60`). The verify gate runs on a tree that differs from the commit the formatted-trees record names.
  - Fix: pass rustfmt's own option for not formatting child modules, or compare the bytes of every tracked `.rs` file before and after. Without either, commit or restore whatever rustfmt touched.
  - A related case I did not run: rustfmt treats a non-root file passed directly, such as `src/foo.rs`, as a crate root when it resolves `mod bar;`.
  - Evidence: `format.go:99-145` (`before` and `Rewritten` cover request files alone), `step.go:88` and `step.go:115-124`.
- **F2 — MEDIUM, design**
  - Location: `internal/sourceformat/rustfmt.go:946-960`.
  - Summary: `manifestEdition` takes the first edition line of the root `Cargo.toml` for every file in the worktree. In a virtual workspace whose members set their own edition, it gives no edition, so rustfmt parses 2018+ syntax as 2015 and fails. Where members' editions differ from the root's, it formats under the wrong edition and style edition, so the step commits churn `cargo fmt` would undo.
  - Fix: take the edition per file from the nearest enclosing `Cargo.toml`, falling back to `[workspace.package]`, and group files by edition into one rustfmt call each.
  - Evidence: `rustfmt.go:939` reads only `filepath.Join(root, "Cargo.toml")`, and `docs/rust-hub.md` names a Cargo workspace as the supported setup.
- **F3 — LOW, design**
  - Location: `internal/gatecli/invocationresults.go:79-83`.
  - Summary: when `writeNextestToolConfig` fails, the cause goes only to the log. The run's message then reads "tier0 wrote no readable JUnit XML file at …/gate.xml", which blames cargo-nextest for the gate's own failure to write its tool config.
  - Fix: keep the prepare error with the results so `RunMessages` names it.
  - Evidence: `invocationresults.go:79-83` and `junitcounter.go:72-78` and `junitcounter.go:125-126`.

**Tool calls**

1. A grep of `junit.go`'s failure naming, `farmattempt.go:315-335`, `lymtemp.MkdirTemp` and `sourceformat.Step` callers: the context lacked how a failure is named, the farm words path, whether the temp path is absolute, and who runs the step.
2. `internal/loomcli/formatstep.go:1-80`: the context lacked how a run calls the format step and what follows it.

I created no throwaway repository.
