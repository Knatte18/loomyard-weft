```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed. The only code change is the `here`/`root`/`data` lines in `docs/research/platform/landlock-trials/run.sh`; the rest of the change set is prose and one link target.

**Findings**

- **LOW**, `run.sh`, `here=$(cd "$(dirname "$0")" && pwd)`: with `CDPATH` exported, the documented relative invocation can fail.
  - Case: `sh docs/research/platform/landlock-trials/run.sh` makes `dirname` give a relative path that starts with neither `.` nor `..`.
  - By POSIX `cd`, when a non-empty `CDPATH` entry resolves it, `cd` prints the directory to stdout, so `here` holds two lines and `git -C "$here"` fails under `set -e`. If the entry resolves to another checkout, `cd` also goes there instead.
  - `CDPATH= cd -- "$(dirname "$0")" && pwd` closes it.
  - This rests on POSIX `cd` behaviour; I did not run it.

The other paths hold:
- A failed `cd` or `git -C` makes the assignment return non-zero, and `set -eu` exits before `mktemp` or any build.
- Run from the repository root, from the script's own directory or by absolute path from outside the repository, `here` is the script's directory and `root` is its checkout.
- `data` and `build` use these values as before.

The fix added or changed no test.

Tool calls: none. No throwaway repositories created.
