```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering everything the diff's changes force outside the lines they touch.

**Affected set, per change**

- **`divide` flag `--rate` (default 1.25 → 0, validation, help).** Covered.
  - The set is the flag help, the Long text, the coordinator spec and the integration test.
  - The coordinator spec no longer mentions `--rate`. My search of the live docs, stencils and specs found no other mention of the old meaning.
- **`divide` output gains `rate` and `rate_from`.** Covered. The only decoder I found is the integration test, which unmarshals `Areas` and ignores other keys. The spec's `jq` reads use the plan file, not this output.
- **`divide()` returns `division`.** Covered. Its only caller is `divideCommand`.
- **`check` now writes state.** Covered: the Long text, the function doc, the coordinator spec, `docs/overview.md:1115`, `pattern/PATTERN-lym-files.md:33` and the `RewriteDirName` doc are all updated. `Check`'s own "changes nothing" (`check.go`) stays true, since the store happens in the CLI. `cmd/lym/sandbox_coverage_test.go:80` stays true.
- **`Block.Bytes` in the plan JSON.** Covered. Plans written earlier read as 0, which `MeasuredRate` skips. `rewrite-trial` holds such a plan. Unknown keys are tolerated, and the write goes through `internal/state`.
- **New file `rewrite/measurements.json`.** Covered in `PATTERN-lym-files`. It collides with no round name (`short`, `long`, `doc`).
- **`DefaultRate` moved to `rate.go`.** Covered. It stays exported, and its uses are in `cli.go` and `rate.go`.
- **`internal/rewriteengine`'s responsibility grows.** `doc.go` is updated. The kernel's line in the package tree of `docs/overview.md` is not (finding 2).
- **Edit directive exception, both engines.**
  - `jobtexts_test.go:81-84`: its phrase still stands only in the owning copies. Covered.
  - `engineterms_test.go`: `run_in_background` stands only in the Claude copy. Covered.
  - `loom-fragment-external-tools.md:5`: still true. Covered.
  - Gate-fixer and weaver "You never run a Bash call in the background": stricter, no conflict. Covered.
  - `shed-template-driver.md`, "How to run the loop": not covered (finding 1).
- **Coordinator spec: steps renumbered, prompt contents, lead count.** Covered. I found no other text that cites its step numbers or the old "6 at once". `rewrite-template-task.md` and `orch-role.md:309` point at it in general terms only.
- **Declared PATTERN changes.** None are declared. The `PATTERN-lym-files` background edit is a forced one.
- **Commit messages.** There are two commits with no trailers. I found no departure from a PATTERN entry that needs one. The messages match the diff.

**Findings**

1. **LOW, consistency, `contracts/stencils/shed/shed-template-driver.md`, section "How to run the loop".**
   - Summary: the driver stencil offers a way to wait that fits only a launch the directive's new exception forbids.
   - The stencil tells the driver to wait "by its completion notice or by `wait <pid>` in the shell that launched it". `wait <pid>` works only for a child the same shell started with `&`.
   - The stencil also renders `{{.edit_directive}}`, which now says "never with `&`, `nohup` or `setsid`".
   - The change description names this driver as a reason the exception covers every role, so its text belongs to this change's set. The old blanket ban already clashed with this text. The diff settles the launch but leaves the `wait <pid>` half.
   - Suggested fix: drop "or by `wait <pid>` in the shell that launched it", leaving the job's own completion. I have not verified how a Codex driver learns of the exit.
   - Evidence: `contracts/stencils/shed/shed-template-driver.md` ("Wait for the job's own exit…"), `contracts/stencils/engine/claude/edit-directive.md:18-19`, `contracts/stencils/engine/codex/edit-directive.md:18-19`.

2. **NIT, consistency, `docs/overview.md:365`.**
   - Summary: the package-tree line for `internal/rewriteengine` lists what the kernel holds, but not the measurements and the rate this diff adds.
   - It reads "(the rounds, a round's plan of blocks and areas, the comment readers per language, and the check of a finished block)". The diff updates `doc.go` and `docs/overview.md:1115` for the same addition.
   - Suggested fix: add "the measurements of finished blocks and the rate taken from them" to the list.
   - Evidence: `docs/overview.md:365`, `internal/rewriteengine/doc.go:7-8`.

**Tool calls**

1. A search for other statements of the detached-process ban, and for other readers of `peak_context`, the lead count and the per-byte rate. My context had only a search on "background" and the rewrite names.
2. The package-tree lines of `docs/overview.md`, "background" in the driver guide and in the raddle, operator-agent and loom stencils, and the history of the driver stencil and the ban. My context had only truncated or partial views of these.

I created no throwaway repository.
