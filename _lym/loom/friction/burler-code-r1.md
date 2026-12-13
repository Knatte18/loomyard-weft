# Fixing the autorun halt review, round 1

The gate runs over the changed packages passed while the tree broke the file-length guard, which lives in `cmd/lym`.
Only a self-check fork caught it.
A fixer that gates the changed packages alone misses the repository-wide guards.
