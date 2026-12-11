---
round: 1
entries:
  - key: npx-cached-package-still-runs
    status: closed
    finding: F1
    reason: "16fd37cac adds npm_config_cache=~/.npm/agent-sessions beside yes=false in the typescript row and 472f9351e exports it home-expanded (hubgeom.go expandHome); on npm 9.2.0 npx tsc with an empty cache ends in canceled, while yes=false alone still prints the cached banner"
---
