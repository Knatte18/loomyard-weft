```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside its own lines.

**Per change, the set found, and whether the diff leaves it right**

1. **`startReload` loses the `skipsSkills` parameter.**
   - Callers: `tickClearing` (watcher.go:1218), `startAutoReload` (watcher.go:1265) and `reloadAfterCompaction` (watcher_compact.go:55). All are updated.
   - No other caller exists; it is unexported.
   - Covered.
2. **`State.ReloadSkipsSkills` (json `reload_skips_skills`) is removed.**
   - Writers: `ResetForFreshLaunch`, `toIdle` and `startReload`. All are updated.
   - Readers: `reloadStep` and both `tickResuming` branches. All are updated.
   - Tests: the assertions in watcher_test.go and watcher_compact_test.go are updated.
   - A search finds no remaining reference in `.go` or `.md` files outside `_lym` and `.lym`.
   - Old state files: `LoadState` uses `state.ReadJSON` over `encoding/json`, which ignores the unknown key, so PATTERN-tolerant-records holds. An older binary's state saved mid-reload at the plugins step now goes to the skills step, which is the intended behaviour.
   - Covered.
3. **A compaction's reload now runs a skills step.** This changes the documented behaviour.
   - doc.go's reload-sequence section is updated.
   - The `Watcher.skills` field comment and the `NewWatcher` doc are updated.
   - The `startAutoReload`, `reloadStep` and `tickResuming` docs are updated.
   - orch-role.md's header comment is updated, but its new text is wrong for the hook path (finding 1).
   - orch-template-reload.md's header comment is updated, with the same problem (finding 1).
   - orch-template-resume.md, orch-template-restart.md and template.yaml's `cycle_mode` comment make no claim about skills after a compaction. They stay correct.
   - `resumecontext.go` `ResumeContext` is the session-start hook that delivers the pointer after every compaction. Its doc makes no claim about the order of skills and pointer, so it stays correct.
   - docs/research/codex/stencil-engine-audit-2026-10-24/report.md:320 and :348 quote the old "a compaction keeps the session's skills" comment. That file is a dated audit, which the prose rule's measurement-report exception covers, so it is not a finding.
4. **PATTERN entries.**
   - PATTERN-stencil-ownership: only comments in the stencils change, with no wording in engine blocks. It holds.
   - PATTERN-tolerant-records: see change 2. It holds.
   - PATTERN-engine-parity: the skills step is the engine-neutral creel `load-skills` command. It holds.
   - My directive declares no PATTERN changes, so the "Declared PATTERN changes landed" check raises nothing.
5. **Commit message and departures.**
   - The message agrees with the diff.
   - The `Root-Cause:` trailer names the defect the diff removes: the `skipsSkills` flag that sent both compaction entry points straight from the plugins step to the pointer.
   - No `Pattern-Departure:` or `Loosened-Check:` trailer is present, and none is needed for this lens.

**Findings**

1. **LOW, consistency.** contracts/orchrole/orch-role.md:13 and contracts/stencils/orch/orch-template-reload.md:3.
   - Both new comments say the skills load before the pointer: "lym loads the orch's skills before the pointer arrives" and "The orch's skills are loaded in their own turn before it".
   - After a compaction, the session-start hook `ResumeContext` delivers the pointer as context and writes the resume mark first. In any phase other than resuming it renders the reload prompt itself (internal/orchengine/resumecontext.go:30-45).
   - The watcher's skills step runs only afterwards, and `typeReloadStep` then skips the typed pointer when `hookDelivered` is true (watcher.go:1319-1323).
   - So on the hook path the skills load after the pointer, and both comments are false there.
   - Evidence: resumecontext.go:12-17 and :30-45; watcher.go:1319-1336; doc.go:201-204.
   - Fix: word both comments so they hold on both paths, for example "lym loads the orch's skills in their own turn; the pointer comes before or after it, depending on whether the session-start hook delivers it."

**Tool calls**
1. A grep over `.go`, `.md`, `.yaml` and `.tmpl` files for text that still says a compaction keeps the skills or skips the skills step. My context held no repository-wide search for stale descriptions.
2. A listing of contracts/stencils/orch plus each stencil's header comment, and a search of docs/contracts/orchcli for text on the reload sequence. My context held only the two stencils the diff changes.
3. The `ResumeContext` definition in internal/orchengine/resumecontext.go. It is the session-start hook path the stencil comments describe, one hop beyond the manifest.
4. A grep for a repository rule on end-of-line comments, plus the `Watcher` struct's comment lines. Needed to judge the changed field comment; no repository rule exists, so it raised no finding.

I created no throwaway repositories.
