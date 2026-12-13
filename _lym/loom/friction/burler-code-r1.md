# Burler fix, code round 1: the board squash

F9's proposed assertion failed on correct code: `git rev-list --exclude` does not apply to `--reflog`,
and a fixture reflog legitimately holds commits the weft branch reaches.
It took temporary probe output in the test and several gate runs to find the refs and settle another form.
