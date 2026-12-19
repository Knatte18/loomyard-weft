# A landing during another landing's deploy fails that deploy

`deploy-race-two-landings` · Task · bug, deploy, landing · starting · Worktree-Create

Depends on: [`dobby-pass-pause-followup-ed4690`](design-dobby-pass-pause-followup-ed4690.md)

Two landings close together on `main` make the first one's deploy fail.

Run `farm-keep-runs-on-septim` landed as 2ac5ac4ff, and its Land row's deploy built and installed lym at that commit.
While its release gate ran, `fixture-pair-add-cheap` landed 09fd48822 on top.
The release step then compared the installed lym's revision with the prime's new HEAD and refused:

`deploy: lym is installed and no release is written: the installed lym is stamped with revision "2ac5ac4ff…", not with the commit 09fd48822… being released`

The Land row halted, although the next landing's deploy releases a tree that holds the first one's commit.

## Expected

A deploy releases the commit it built, or the Land row passes when a later landing's deploy already covers its commit, and two landings' deploys never run over each other.
