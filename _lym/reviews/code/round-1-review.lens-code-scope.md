```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Decisions.** The answer key is a decision record alone. These are the goal points under `## Goal`; the record has no `Added after Discussion` entries.
- **G1:** log everything an agent searches for and fetches on the web: what was searched, which page, by which session and run (Seen).
- **G2:** the network stays open and no proxy is built (Seen).
- **G3:** a tool hook logs each WebSearch query and each WebFetch URL with its session and run, before the tool runs, at no cost in tokens (Idea).
- **G4:** the log sits beside the event record (Idea).
- **G5:** a hook is a log, never a barrier (Idea).
- **G6:** the run first confirms that a PreToolUse hook receives WebSearch's `query` and WebFetch's `url` (Probed).

**Per change**
- **C1:** the `hubevents` web log, with `KindWebSearch`/`KindWebFetch`, `WebLogFileRel`/`WebLogFilePath`, the `Session` key on `Event` and `Draft`, `Recorder.AppendWeb` with the `recordFile` split, and the `Replayer` claiming and merging the web log. Traces to G4 and G1. The `write`/`commit`/`Apply` signature changes and the `mergeByLineID` extraction are forced by C1.
- **C2:** `lymdirs.HubWebLogFileName`. Traces to G4.
- **C3:** `boardengine.RecordWebLookups`. Traces to G1 and G4.
- **C4:** `shuttleengine.WebHookVerb`, the `WebLookup` struct, the `WebLookupParser` interface and `shuttleengines.WebLookupParser`. Traces to G3.
- **C5:** the claudeengine web hook (`weblog.go`), its entry in `buildSettings` and `buildOpenSettings`, and `hookCommand.Async`. Traces to G3 and G5.
- **C6:** the `shuttlecli` `hook-web` verb and its skip in the PersistentPreRunE. Traces to G3 and G1.
- **C7:** the regenerated settings golden, the count changes in `command_test.go` and `settings_test.go`, and the new tests in `hubevents_test.go`, `hookweb_test.go` and `weblog_test.go`. Forced by C1 and C5.
- **C8:** `docs/overview.md`, `PATTERN.md`, `pattern/PATTERN-hub-events.md`, `pattern/PATTERN-sole-parsers.md` and the package `doc.go` files. Forced by C1 to C6, since each describes what C1 to C6 changed.
- **C9:** the preamble of `docs/research/platform/area-access-probes-2026-12.md` and its line in `docs/research/README.md`. Forced by `PATTERN-research-preamble`: a change that acts on a study updates its preamble and index entry.
- No change in the diff lacks a trace.

**Per decision**
- **G1:** C1, C3 and C6. Only partly built: Codex sessions are left out (finding 2).
- **G2:** nothing to build, and the diff adds no proxy. Met.
- **G3:** C4, C5 and C6.
- **G4:** C1, C2 and C3.
- **G5:** C5 (`async: true`, `; true`, output discarded) and C6 (always exits 0).
- **G6:** no change builds it (finding 1).

**Findings**

1. MEDIUM · scope · `internal/shuttleengine/claudeengine/weblog.go:32-37` (`WebLookup`)
   - Summary: G6 is not done. The entry says the run confirms the `query` and `url` fields first. The diff confirms neither, and adds a fallback that logs the whole tool input when the field is missing.
   - Evidence: the decision record's `## Goal` Probed section says "the run confirms the fields first". The commit message of `6e351a1b3` says the fields "were read from a summary of Claude Code's hooks page". `_lym/landing/summary.md`, under "Fields read from a summary", says `query` and `url` were read only through a summary.
   - Fix: either confirm both fields from a verbatim source or a real hook capture, and record the result in the study and the change description; or have the parent record that a fallback replaces the confirmation.

2. MEDIUM · scope · `internal/shuttleengine/codexengine/command.go:290-303`
   - Summary: G1 says everything an agent searches for or fetches is logged, but Codex sessions get no web hook. Nothing in the diff shows that a Codex session has no web tool to hook.
   - Evidence: the decision record's Seen section says "Everything an agent searches for and fetches on the web is to be logged". The Codex hook assembly at `codexengine/command.go:290-303` builds PreToolUse and PostToolUse entries but no web entry. The summary's "Claude only" design decision says "Codex sessions carry no web hook". The holistic and affected-set reviews may file this under PATTERN-engine-parity; dedup with theirs.
   - Fix: either install the equivalent hook for Codex's web tool, or show that a lym-launched Codex session has no web tool and state that in the change description.

No unrequested-scope findings.

Tool calls: none; everything I needed was already in the inherited context. I created no throwaway repository.
