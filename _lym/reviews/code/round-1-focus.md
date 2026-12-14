---
round: 1
focus:
  - "internal/sourceformat/rustfmt.go with the format step that calls it (format.go and its callers): settle which files a rustfmt run on a changed .rs file can rewrite, including out-of-line child modules the branch did not change, what the step then commits or leaves in the worktree, and whether docs/rust-hub.md's Formatting section says what happens."
  - "internal/sourceformat/rustfmt.go manifestEdition and rustfmtTool: settle whether the first matching edition line of the root Cargo.toml is the right edition for every layout the hub doc supports (a virtual workspace, members with their own edition, an edition line in another table), and whether the working directory and argument order of the call let rustup and rustfmt.toml apply as the comments and docs claim."
  - "internal/gatecli/nextest.go, invocationresults.go and internal/langtable/counters.go: trace one nextest invocation end to end. Settle where the tool config file and JUnit file live, whether invocations or concurrent runs can share or leave behind nextest-tool.toml, how a failed prepareResults ends the tier, what a nextest tier without results: junit does, and whether every path to the farm keeps the tier local."
  - "The words the gate owns for nextest: settle against cargo-nextest's real command line whether nextestOwnedResultsWord catches every way a call or a tier command can move the run off the lym-gate profile or JUnit path, and refuses no legitimate word (including words after a bare --). Settle too whether the exit codes and their meanings are cargo-nextest's."
  - "docs/rust-hub.md and the rust preset in languages.yaml: check each factual claim against the code and against cargo's behavior (the build step, shared_build, the gate keys table against the template, inert paths, refuse_raw, Rename pairs, the fixer cap), and settle whether the doc states which of a crate's tests, such as doctests, the gate's commands never run."
  - "Missed sites for the new language, counter and formatter: search for places that enumerate the rows with a preset, the counter kinds, the formatter kinds, the lens sets or the programs taken from PATH (config templates, package docs, command help, docs/) and settle whether each names rust, nextest or rustfmt where it should."
  - "Tests: settle whether TestNextestJUnitContract exercises the words as a gate run builds them and pins the claims the comments rest on (absolute junit.path, exit 4 with an empty run), whether it ran or skipped here, and whether the rewritten refusal cases in preset_test.go and langtable_test.go still check what their names say."
---

The run has a decision record and no plan, so scope is measured against the record's Goal section and the
sizing section of `docs/research/harness-gap-survey.md` it names.
The new behaviour sits in two places that depend on an external program's conduct, cargo-nextest and rustfmt;
the rest is table rows, config and prose, where the questions are accuracy and missed sites.
