<!-- This is where a session that changes code in a task's worktree runs its shell commands, and how it names paths in them.
     gatefix-fragment-fix-rules, the Webster implementer body and the Weaver batch template include it, with no pipeline.
     Its one marker, {{.worktree_root}}, is filled from the includer's values.
     It includes the engine blocks standing-instructions and absolute-paths.
lym-stencil: sha256=778af2090cb6586151dc7f5653945def02ea145abe79584f566311657cab38b1 build=47abf96d228305f5459b16602b6a8fa83878b4c5 time=2026-12-18T13:19:14Z -->

Your session's working directory already is the worktree root, `{{.worktree_root}}`: run every Bash command from there, give the paths in Bash commands worktree-relative, and follow the gate rule in {{template "engine-standing-instructions"}} for `cd` and for quick checks.
{{template "engine-absolute-paths"}}
