# Cover the plugin install and two setup refusals in getting started

`docs/getting-started.md` left out three things a new setup meets:

- `update-plugins.sh` mirrors only plugins that are already installed, so a first run installs none.
  The guide now gives `claude plugin marketplace add ./` and `claude plugin install ly@loomyard` before it.
- `update-plugins.sh` refuses a `HEAD` that is not on `origin/main` after a fetch, not only a dirty tree.
  The guide names both refusals.
- The first clone of a two-repository hub refuses a records repository that holds content but none of LoomYard's records, as a guard against swapped URLs.
  The guide names `--force-bootstrap` as the way through once the argument order is checked.
  A `--single-repo` clone has no such guard.

Documentation only; no behaviour changes.

## Merge danger

**Door:** two-way
**Blast radius:** docs
