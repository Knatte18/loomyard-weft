---
round: 2
focus:
  - "The typescript row's session guard (session.settings in internal/langtable/languages.yaml): in a directory with no node_modules, does `npx <package the project does not hold>` run anything, both when npx's cache (<npm cache>/_npx) already holds the package, such as tsc@2.0.4, and when it does not? Check with and without a TTY and with a project .npmrc setting yes=true."
  - "Side effects of the guard's mechanism: which other npm commands that a session or an unconfined local gate build runs (npm ci included; internal/gatecli/run.go gateEnv inherits os.Environ()) read the settings the row exports, and does any of them change behaviour?"
  - "sessionEnv in internal/hubgeom/hubgeom.go: when the gate config exists but fails to load (invalid value, retired key, newer-build refusal), what reaches strand panes (paneEnvExports in internal/reedengine/panebin.go) and the rename checks (RenameCheckRunnerWithEnv in internal/languageconfig/renamecheck.go)? Do the doc comment, the log message and the paneEnvExports warning agree with that behaviour?"
  - "Statements of what the session setting does and how far it reaches, in docs/typescript-hub.md, docs/languages.md, the comment above session.settings in internal/langtable/languages.yaml, the preamble of docs/research/typescript-hub-trial.md and its entry in docs/research/README.md: do they match the code and the npm behaviour, including npx's error output, confined gate shells (internal/gatecli/tenting.go confinedEnv) and farm runs (internal/gatecli/farmattempt.go farmEnv)?"
---
