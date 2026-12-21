# Changelog — bore-soplos

## 1.4.0 — 2026-12-21

### Added

- `0001-bore-7.4.patch` — BORE for Linux 7.4. Made from the 7.3.10 patch: the only hunk that no longer applied was the `futex_do_wait()` one in `kernel/futex/waitwake.c`, because 7.4 tests `hrtimer_sleeper_task_get(timeout)` instead of `timeout->task`; the `futex_waiting` hook follows it. The rest applies with line offsets only, and stacks with the X3D and ISA level patches without fuzz in BORE. Applies to the kernel.org `v7.4` tarball. Not compiled or boot-tested.

## 1.3.1 — 2026-12-20

### Fixed

- `0001-bore-7.3.patch` — did not apply to Linux 7.3.10 (3 of 24 `fair.c` hunks failed): upstream renamed `requeue_delayed_entity()` to `requeue_delayed_task()` and removed its second caller in `enqueue_task_fair()`. The patch follows the new name and applies to 7.3.10 without offsets or fuzz; it no longer applies to 7.3.9 and earlier. `kernel/sched/` compiles; not boot-tested.

## 1.3.0 — 2026-11-08

### Added

- `0001-bore-6.18.patch` — BORE 7.0.0 for the Linux 6.18 long-term line. It is
  firelzrd's `0001-linux6.18.48-bore-7.0.0.patch` copied without changes. It
  applies to 6.18.62 with `patch -p1 --fuzz=0` (14 files, line offsets only);
  the CachyOS patch for 6.18 does not (2 of 24 hunks fail). Not yet compiled or
  boot-tested.

## 1.2.0 — 2026-10-29

### Added

- `0001-bore-7.3.patch` — BORE 6.8.0-rc1 port to Linux 7.3. The 7.2 patch
  does not apply (9 of 23 `fair.c` hunks fail) because 7.3 reworked the fair
  class: the hooks moved to `update_curr()` after `update_deadline()`,
  `__dequeue_task()`, `update_curr_eevdf()` and the new
  `requeue_delayed_entity()` signature, and `reweight_task_by_prio()` now
  reweights a queued task through `reweight_task_fair()` so the BORE priority
  reaches the EEVDF weight (`se->h_load`).

### Changed

- README: soplos-kernel-installer now tries this repo first, then firelzrd
  and CachyOS, the same order as zen-soplos.

### Notes

- Verified with `patch -p1 --dry-run` against the kernel.org `v7.3` tarball,
  all 13 touched files, no offset, no fuzz.
- Not yet compiled or boot-tested. The 7.3 BORE kernels published before this
  patch were built without BORE (the installer went on without the patch).

## 1.1.0 — 2026-08-17

### Added

- `0001-bore-7.2.patch` — BORE 6.8.0-rc1 rebase for Linux 7.2. Applies clean
  against real 7.2 sources with plain line-offset only (up to 2 lines in
  `fair.c`), no fuzz, no failed hunks — no logic changes needed relative to
  the 7.1 line.

### Notes

- Verified with `patch -p1 --dry-run` against kernel.org tag `v7.2`, all 13
  touched files.
- Compiled and boot-tested on real hardware (`7.2.5-soplos-bore-ntsync-v3`,
  currently in production use).
- Kernel 7.2 was released 2026-08-16; no upstream BORE source had a 7.2
  build ready at time of writing, which is what this rebase is for.

## 1.0.0 — 2026-07-25

Initial release.

### Added

- `0001-bore-7.1.patch` — rebase of firelzrd's BORE 6.6.3 patch
  (`patches/stable/linux-7.1-bore/0001-linux7.1-rc1-bore-6.6.3.patch`) so it
  applies against Linux 7.1.5.

### Fixed

- The `dequeue_task_fair()` hook in `kernel/sched/fair.c` was anchored on the
  `util_est_update(&rq->cfs, p, flags & DEQUEUE_SLEEP)` call, which the 7.1.5
  stable backport removed (moved into `update_load_avg()` behind
  `UPDATE_UTIL_EST`). Re-anchored the same hook (unmodified logic) after
  `util_est_dequeue(&rq->cfs, p)` instead. All other 20 hunks in the patch
  were unaffected (offset only, no fuzz).

### Notes

- Verified with `patch -p1 --dry-run` against kernel.org tag `v7.1.5`
  (stable branch), all 13 touched files.
- Compiled and boot-tested on real hardware.
- Not submitted upstream. Soplos Linux rebase of firelzrd/bore-scheduler.
