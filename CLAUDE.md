# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## This fork

This is a personal fork at `https://github.com/Donwulff/xfsprogs-dev.git`. Upstream is kernel.org (see below). Branch layout:

| Branch | Purpose |
|---|---|
| `master` | pristine mirror of `upstream/master`; never commit here |
| `fsr-*`, `repair-*`, etc. | one topic branch per upstream-bound feature (rebased on `upstream/master`) |
| `local-docs` | fork-only files (`CLAUDE.md`, `WORKFLOW.md`, etc.); never merged into feature branches |
| `local` | disposable integration branch — octopus-merge of feature branches + `local-docs` for local builds |

Day-to-day development happens on `local`. This file (`CLAUDE.md`) lives on `local-docs`, so if you checked out a clean topic branch you won't see it — that's intentional. See **`WORKFLOW.md`** (same branch) for the full cheatsheet: syncing with upstream, building the integration branch, generating `git format-patch` series for both `linux-xfs@vger.kernel.org` and RedHat RPM rebuilds.

## Repository

xfsprogs — the userspace utilities for the XFS filesystem. Primary tools:

- `mkfs.xfs`, `xfs_repair`, `xfs_db`, `xfs_logprint`, `xfs_growfs`, `xfs_copy`, `xfs_metadump`/`xfs_mdrestore`, `xfs_estimate`, `xfs_rtcp` — format / diagnose / dump-and-restore.
- `xfs_io` — the interactive swiss-army ioctl/syscall driver used by xfstests.
- `xfs_quota`, `xfs_fsr`, `xfs_freeze` — operational tools.
- `xfs_scrub` + `xfs_scrub_all` — online metadata verifier (systemd units + cron helper included). Built when `./configure --enable-scrub=yes`.
- `xfs_spaceman` — interactive space / freespace / trim / health tool.

Pure C, autoconf + recursive Make, GPL-2.0 (SPDX tags throughout). Version in `VERSION`, release notes in `doc/CHANGES`, install notes in `doc/INSTALL`, env-var knobs in `doc/README-env-vars.txt`, sparse usage in `doc/sparse.txt`.

Upstream development is on kernel.org (`git://git.kernel.org/pub/scm/fs/xfs/xfsprogs-dev.git`) with patches sent to the `linux-xfs@vger.kernel.org` mailing list via `git send-email` — there is no upstream GitHub PR workflow.

## Build

`make` (or `make -j8`) alone does everything: the top-level Makefile has rules that regenerate `configure` from `configure.ac` (libtoolize + aclocal + autoconf) and run `./configure` before recursing into the subdirs. No explicit bootstrap step is needed on a fresh clone.

```
make -j8                 # build; V=1 for verbose commands
sudo make install        # binaries + man pages
sudo make install-dev    # libhandle headers / static libs for third parties
```

Pass configure flags via `LOCAL_CONFIGURE_OPTIONS` (the Makefile forwards it to `./configure`):

```
LOCAL_CONFIGURE_OPTIONS="--enable-scrub=yes --enable-lto=yes" make -j8
```

`./configure --help` lists all flags. Ones that actually move the needle: `--enable-scrub=yes` (off by default; builds `xfs_scrub` + its systemd/cron artifacts), `--enable-lto=yes`, `--enable-gettext=no`, `--enable-readline=yes` / `--enable-editline=yes` (line editor linked into `xfs_db`/`xfs_io`/etc.).

Deps worth knowing: `libuuid` (uuid-dev), `libblkid`, `libinih` (INI parser used for mkfs config files; if the distro doesn't package it, source is at https://github.com/benhoyt/inih), optional `libicu` for `xfs_scrub` unicode checks, optional `liburcu` for RCU.

Useful env vars (export before build):

- `OPTIMIZER=-O1` + `DEBUG=-DNDEBUG` — production-style build (in-tree default keeps asserts on).
- `LIBXFS_LEAK_CHECK=1` — at runtime, warn + `exit(1)` if the zone allocator leaks. Handy while developing libxfs changes.
- `XFS_SCRUB_*` (see `doc/README-env-vars.txt`) — debug knobs active only when `xfs_scrub -d` is passed.

Clean targets: `make clean`, `make distclean` (also config output), `make realclean` (also generated autoconf files). `make deb` builds Debian packages.

### Static analysis / lint

Sparse is wired into the top-level Makefile:

```
make C=1                 # run sparse alongside every compile
```

`CHECK_OPTS` already includes `-Wbitwise -D__CHECK_ENDIAN__` etc., which is the important set — xfsprogs relies heavily on `__be*` / `__le*` annotations on on-disk structures and `-Wbitwise` catches mismatches.

`tools/find-api-violations.sh` enforces the libxfs API convention (see below) — run it after touching tool code that calls into `libxfs/`.

### Tests

There is **no in-tree test target**. Functional tests live in the separate `xfstests` project (https://git.kernel.org/pub/scm/fs/xfs/xfstests-dev.git). `make install-qa` exists only to install helpers that xfstests consumes.

## Architecture

### Library stack

Tools link against a layered set of in-tree libraries. Inter-directory deps are declared explicitly at the top of the root `Makefile` — changing a shared header means every listed dependent has to still compile.

- **libxfs** — userspace port of the kernel's `fs/xfs/libxfs/*`. Contains on-disk-format structs, btree/allocator/dir2/attr/inode-fork/transaction-reservation logic, plus a userspace buffer cache (`cache.c`, `buf_mem.c`), transaction wrapper (`trans.c`), in-memory xfiles/xfblobs (`xfile.c`, `xfblob.c`), and block-device I/O (`rdwr.c`, `topology.c`). Files named `xfs_*.c` / `xfs_*.h` are kept **in sync with the kernel**; see the kernel-sync section below. Public API in `include/libxfs.h` plus the `include/xfs_*.h` headers. Platform shims: `libxfs/kmem.c`, `libxfs/linux.c`.
- **libfrog** — the big post-3.x structural change: the shared "xfsprogs utility belt". Anything that's xfsprogs-specific but not on-disk-format lives here — bulkstat wrappers (`bulkstat.c`), fsgeom/fsproperties/fsprops, `paths.c` (mount-table walkers), `convert.c` (size parsing with K/M/G/T suffixes — `cvtnum()`), bitmap/avl64/radix-tree/ptvar/list_sort, a histogram helper, scrub ioctl wrappers, logging, crc32c, random bytes. If you're about to write a general helper in a tool subdir, check libfrog first.
- **libxlog** — log reading/recovery (`xfs_log_recover.c`). Used by `xfs_repair`, `xfs_db`, `xfs_logprint`, `xfs_copy`.
- **libxcmd** — the *interactive* command-dispatch framework (command table, help, readline line input, quit). Shared by `xfs_db`, `xfs_io`, `xfs_quota`, `xfs_spaceman`, `xfs_scrub`, etc. Much thinner than it used to be — most of the old contents migrated to libfrog.
- **libhandle** — userspace wrappers around the XFS open-by-handle ioctls. Installed as a public library (`install-dev`) and consumed by `xfs_fsr`, `xfs_io`, `xfs_scrub`, and external tools.

### Tool subdirs (`TOOL_SUBDIRS`)

Each is its own subdir with a `Makefile`. Interactive tools (`db`, `io`, `quota`, `spaceman`) share a pattern: an `init.c` registers per-subcommand `*_init()` functions against libxcmd's command table, and each subcommand gets one `.c` file — adding a new `xfs_io` command means `io/foo.c` + wiring `foo_init()` into `io/init.c`'s `init_commands()` + adding the source to `io/Makefile`.

Several user-facing commands are actually shell wrappers installed alongside the C binary: `db/xfs_admin.sh`, `db/xfs_metadump.sh`, `db/xfs_ncheck.sh`, `io/xfs_freeze.sh`, `io/xfs_mkfile.sh`, `io/xfs_bmap.sh`, `spaceman/xfs_info.sh`, `scrub/xfs_scrub_all.py.in`. Don't forget these when changing behavior.

`scrub/` is phase-structured (`phase1.c` … `phase8.c`) and ships systemd units (`xfs_scrub@.service.in`, `system-xfs_scrub.slice`) plus `xfs.rules` udev rules — changing scrub's operating model often means editing the units too.

### Build machinery

`include/builddefs.in` (configure → `include/builddefs`) + `include/buildrules` drive every subdir Makefile. `LTCOMMAND` = binary, `LTLIBRARY` = libtool library; `CFILES`/`HFILES` feed automatic dep generation via `makedepend`.

## libxfs ↔ kernel sync (important)

The `libxfs/xfs_*.c` and `include/xfs_*.h` files are copies of kernel code from `fs/xfs/libxfs/` and `fs/xfs/`. The project keeps them bit-for-bit aligned with the kernel, and there is explicit tooling for the sync:

- `tools/libxfs-apply` — cherry-picks a kernel commit (or applies a patch) into the xfsprogs libxfs tree, with `Signed-off-by` handling. Run from the xfsprogs working tree; takes `--source <kernel-repo> --commit <sha>` or `--patch <file>`.
- `tools/libxfs-diff` — diffs an xfsprogs libxfs tree against a kernel tree so you can see drift.
- `libxfs/libxfs_api_defs.h` — maps kernel `xfs_foo` names to the exported `libxfs_foo` symbol. **Tool code must call `libxfs_foo`, not `xfs_foo`.** The wrappers are the entry points that go through the userspace transaction / buffer-cache shims.
- `tools/find-api-violations.sh` — greps tool dirs for:
  1. bare `xfs_*(` calls that should be `libxfs_*(`;
  2. assignments of libxfs return values that aren't negated (libxfs returns positive errno; tools treat them as negative, so `err = libxfs_foo(...)` without a minus sign is a bug).

So: when fixing a bug in `libxfs/xfs_*.c`, first check whether the fix belongs upstream in the kernel (patches usually flow kernel → xfsprogs, not the other way). Keep the userspace shims in `include/` (`kmem.h`, `atomic.h`, `list.h`, `spinlock.h`, `xfs_trace.h`, etc.) doing their translation job rather than editing the shared sources to paper over kernel-vs-userspace API differences.

## Conventions worth knowing

- **Endian-annotated types** (`__be16/32/64`, `__le*`) are pervasive on on-disk structs. Always go through `be*_to_cpu` / `cpu_to_be*` (or `xfs_arch.h` wrappers); sparse `-Wbitwise` is the safety net.
- **On-disk format changes** almost always touch a matching set: `libxfs` (shared code path), `mkfs` (writes it), `xfs_repair` + `xfs_db` (validates/inspects it), sometimes `xfs_scrub`.
- **Man pages** live under `man/` (organized by section), not next to each tool. Update these alongside any user-visible option or default change.
- **SPDX license headers** are used on new files (`// SPDX-License-Identifier: GPL-2.0`); match the surrounding file's style when adding code.
- **Error return convention:** libxfs functions return positive errno; callers in tool code negate on assignment (`error = -libxfs_foo(...)`). `find-api-violations.sh` flags violations.
- **libfrog helpers use an `xfrog_` prefix** (`xfrog_bulkstat_single`, `xfrog_defragrange`, …). Parallel to the `libxfs_` discipline — when calling a libfrog wrapper from a tool, use the `xfrog_` form; add new helpers with the same prefix.
- **Commits intended for upstream (`linux-xfs@vger.kernel.org`) need `Signed-off-by:` per kernel.org DCO.** Add one line per commit matching the committer's `git config user.*`. Skippable only if the change is strictly local to a fork.
