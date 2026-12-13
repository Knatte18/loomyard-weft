# Refuse a newly written deploy@ autonomy cell instead of accepting it silently

`deploy-cell-silent-accept` · Note · bug, dobby, config

## Seen

The skip in `internal/dobbyengine/autonomycells.go` that keeps a leftover `deploy` override from refusing config writes
also accepts a newly written `deploy@…` entry without a word (3f489b06d, under To check by hand).

## Idea

Let the skip cover only an entry already on disk before the change, and refuse or warn on a new `deploy@…` cell.
