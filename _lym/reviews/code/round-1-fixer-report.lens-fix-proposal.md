```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out (F1 option (a), F2, F3, F4).

**LOW: `docs/typescript-hub.md`, the new "Bound:" paragraphs, and the matching bullet in `_lym/landing/summary.md`**

- **Summary:** moving the whole cache (F1 option (a)) also stops a bare `npx <tool>` that ran before from a warm `~/.npm/_npx`, including tools the project never meant to hold, and no bound says so.
- **Case:** an operator or project has an MCP server or helper configured as `npx <pkg>` without `-y`, installed once into `~/.npm/_npx`. A strand pane exports `npm_config_cache=~/.npm/agent-sessions` ahead of its launch command, so the agent process and its children look in an empty `_npx`. With `yes=false`, that command now ends in `canceled`.
- **Evidence:** `libnpmexec/lib/index.js:221-244` resolves the install directory under `<cache>/_npx` and throws when `yes === false`. The bounds written mention only the re-download on first install and the replaced npmrc location. `npx -y` still works, but downloads again.

F1's mechanism otherwise holds against the cases I built. F3 is no worse than before the branch for a broken gate config, and F4's wording matches `confinedEnv` and `farmEnv`. F2 has no case beyond the one above.

Not verified: whether a session launched inside tenter keeps the pane's exports and can write `~/.npm/agent-sessions`.

Throwaway repositories created: none.

Tool calls:
- One `grep` over `docs` and `internal` for tenter environment docs and `npx`-launched MCP configs, which my context did not hold. It found neither.
