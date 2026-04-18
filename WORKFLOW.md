# Fork workflow cheatsheet

Personal workflow notes for this fork. Never merged into upstream-bound branches.

## Remotes

```
origin    → https://github.com/Donwulff/xfsprogs-dev.git   (this fork)
upstream  → https://git.kernel.org/pub/scm/fs/xfs/xfsprogs-dev.git
```

## Branch layout

| Branch | Purpose | Ever submitted to linux-xfs? |
|---|---|---|
| `master` | mirror of `upstream/master`, no local commits | — |
| `fsr-*`, `repair-*`, etc. | one topic branch per upstream-bound feature | yes (via `format-patch`) |
| `local-docs` | CLAUDE.md, this file, `.gitignore`, RPM tweaks | never |
| `local` | integration branch for local builds | never |

## Starting a new feature

```
git fetch upstream
git checkout -b fsr-newthing upstream/master
# … edit, commit with Signed-off-by: line …
git push -u origin fsr-newthing
```

Commit message style: `xfs_fsr: lowercase terse action` (match `git log --oneline`). Every commit ends with `Signed-off-by: Donwulff <donwulff@nic.fi>`.

## Syncing master with upstream

Do this whenever `linux-xfs` has merged new work you want:

```
git fetch upstream
git checkout master
git reset --hard upstream/master
git push --force-with-lease origin master
```

Then rebase live topic branches onto the new master:

```
git checkout fsr-reserve
git rebase upstream/master
git push --force-with-lease origin fsr-reserve
```

Repeat for any other topic branch that's still active. Branches already merged upstream can be deleted.

## Building locally with everything applied

Rebuild the `local` integration branch from scratch. It's disposable — never push it.

```
git branch -D local 2>/dev/null
git checkout -b local upstream/master
git merge --no-ff fsr-reserve fsr-early-change fsr-iothrottle local-docs
make -j8
```

If the octopus merge fails (conflicts), do the merges sequentially:

```
git branch -D local 2>/dev/null
git checkout -b local upstream/master
git merge --no-ff fsr-reserve
git merge --no-ff fsr-early-change       # resolve conflicts
git merge --no-ff local-docs
```

Pass configure options via the Makefile's env hook:

```
LOCAL_CONFIGURE_OPTIONS="--enable-scrub=yes --enable-lto=yes" make -j8
```

## Submitting a patch series upstream

```
git format-patch -N --cover-letter -o out/ upstream/master..fsr-reserve
$EDITOR out/0000-cover-letter.patch     # write a real cover letter
git send-email --to=linux-xfs@vger.kernel.org \
               --cc=djwong@kernel.org \
               out/*.patch
```

Darrick J. Wong (`djwong@kernel.org`) is the xfsprogs maintainer; CC him explicitly. One-off fixes without a cover letter: drop the `--cover-letter` flag and the `0000-*.patch` file won't be generated.

## Generating patches for a RedHat RPM rebuild

```
git format-patch -N -o rpm-patches/ upstream/master..fsr-reserve
```

Then in the RPM spec file:

```
Patch100: 0001-xfs_fsr-fix-underflow-in-insufficient-freespace-check.patch
Patch101: 0002-xfs_fsr-add-r-option-to-configure-the-free-space-res.patch
Patch102: 0003-xfs_fsr-accept-a-percentage-for-the-free-space-reser.patch
```

and under `%prep`:

```
%patch -P 100 -p1
%patch -P 101 -p1
%patch -P 102 -p1
```

Pick `Patch100+` (not `Patch0+`) to leave room for the distro's own patches.

## Common operations

| Want to | Run |
|---|---|
| See what's local vs. upstream | `git log --oneline upstream/master..HEAD` |
| See what changed in a branch | `git diff upstream/master..fsr-reserve -- fsr/ man/` |
| Drop a half-baked topic branch | `git branch -D fsr-newthing; git push origin :fsr-newthing` |
| Preview the merge before doing it | `git merge-tree upstream/master fsr-reserve fsr-early-change` |
| Rebuild just one tool | `make -C fsr` (after a top-level `make` has run once) |
| Run sparse on a build | `make C=1 2>&1 \| grep -v '^    \['` |
