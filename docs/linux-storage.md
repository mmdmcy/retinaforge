# Linux storage workbench


An open, reproducible investigation of severe Linux write-latency stalls on the
exact `MacBookPro11,3` + `APPLE SSD SM1024F` combination above.

There is still **no AHCI / `FLUSH CACHE EXT` production patch**. There
**is** a recreatable daily-root stack: **btrfs on LUKS2** stayed
millisecond-class under a Darwin-mirror `fdatasync` probe (2026-08-19).
The ~1.1 s tax is **ext4 on dm-crypt**. Do not skip LUKS as a hard
rule, and do not put ext4 on the mapper.

Note:
[`docs/source-notes/2026-08-19-omarchy-luks-btrfs-sync.md`](source-notes/2026-08-19-omarchy-luks-btrfs-sync.md).

The project starts with Ubuntu and Linux Mint because they provide a stable
kernel and packaging baseline. Debian, Fedora, and Arch can use the same
reproduction and validation harness later; changing distributions alone is not
assumed to change the underlying `ahci` driver path.

Project status on 2026-08-19: **Omarchy 4 is the accepted internal Linux
daily** (LUKS2 + btrfs, 2 GiB `/boot` ESP, zram, stock **nouveau** lid
at 2880×1800). Do not port `force_igd`. Userspace durable sync on that
home volume stayed ~8 ms. Big Sur remains on a shrunk APFS slice. The
2026-07-30 appliance/USB work below remains the AHCI capture harness;
do not treat the Omarchy install as that trace.
See [`docs/linux-native-roadmap.md`](linux-native-roadmap.md) for the
storage and graphics gates.

### Storage goal

Determine whether this exact failure has a narrow, safe Linux fix that could
later be evaluated on separately identified affected machines:

- bounded storage latency during ordinary application writes;
- no desktop-wide freezes while package managers or journals write;
- a supported, updateable Ubuntu/Mint kernel path;
- controller-specific configuration or kernel quirks that are explicit,
  reproducible, and reversible.

### Confirmed first-target failure mode

The first Apple/Samsung controller exposes a standard AHCI interface. Linux
6.8 testing produced roughly 0.8-10 second durability stalls; authenticated
upstream Linux 7.1.3 is materially better in a light raw probe, but an
**ext4-on-dm-crypt** workload still produces repeated roughly 1.1-second
flush tails under the stock legacy-INTx quirk. **btrfs on LUKS2** did
not show that userspace tax (2026-08-19). Generic SMART health remains clean, ordinary
data writes are fast, and that legacy path records no ATA timeout or reset.
Big Sur completes strict `F_FULLFSYNC` in milliseconds on the same SSD, so the
missing cross-OS difference remains an active investigation.

This repository does not assume a failing SSD, does not disable filesystem
integrity guarantees as a default, and does not treat a new Linux distribution
as a fix until it demonstrates a different result.

### Storage layout

- `scripts/collect-controller-state.sh` — sanitized controller-state capture.
- `scripts/prepare-kernel-source.sh` — fetch and authenticate the exact signed
  upstream stable tag used by the native baseline.
- `scripts/build-readonly-baseline.sh` — build the deterministic external-only
  Linux/GRUB capture appliance.
- `scripts/build-msi-diagnostic.sh` — build the opt-in MSI diagnostic variants
  used by the staged physical tests.
- `scripts/write-readonly-baseline-usb.sh` — provision an explicitly selected
  removable USB with destructive-operation guards and read-back verification.
- `scripts/prepare-lab-backup-usb.sh` — erase an explicitly selected removable
  USB into a small Linux lab/report volume plus a separate APFS backup target.
- `scripts/run-latency-probe.sh` — bounded `fdatasync()` latency probe with
  optional block trace capture.
- `scripts/summarize-block-trace.py` — summarize flush-like block request
  latency from a local, ignored ftrace capture.
- `docs/architecture.md` — the storage-path model and boundaries.
- `docs/experiment-plan.md` — the staged validation and patch plan.
- `docs/findings.md` — public technical findings, measurements, negative
  results, and the strict macOS discriminator result.
- `tools/linux-fdatasync-probe.py` — 1 MiB write + `fdatasync`/`fsync`
  on a real directory (not tmpfs). Used for the 2026-08-19 LUKS2+btrfs
  check.
- `docs/macos-fullfsync-test.md` — the decisive macOS benchmark procedure.
- `docs/linux-driver-upstream-roadmap.md` — local-fix-first driver development,
  validation, authorship, and upstream submission plan.
- `docs/storage-development-plan.md` — what would actually be built, where it
  sits in the Linux I/O path, and the evidence gate for each implementation.
- `docs/native-readonly-baseline.md` — build, safety, physical boot, recovery,
  and state-comparison procedure for the first current upstream capture.
- `patches/` — diagnostic, proposed, and validated kernel patches, with each
  artifact's status documented separately.

No raw machine captures belong in this repository. The collector redacts serial
numbers by default; keep full captures locally under an ignored directory.

### Current evidence

The first target matches an existing upstream AHCI quirk for PCI ID
`144d:1600`: Linux disables MSI for this Apple/Samsung controller because NCQ
timed out with MSI enabled on older kernels. The stock upstream baseline uses
legacy INTx, while Big Sur reports MSI enabled and NCQ queue depth 32.

The first target exactly matches
[Red Hat Bug 1271863](https://bugzilla.redhat.com/show_bug.cgi?id=1271863),
which was closed for Fedora 22 end-of-life rather than fixed. Local traces and
direct ATA probes reproduce the unresolved command latency. NCQ, non-NCQ FUA,
both flush opcodes, cache write-through, power management, and barrier
suppression have all failed acceptance testing.

An external-only diagnostic kernel carries a DMI- and PCI-scoped opt-in that
clears only the existing no-MSI flag. Read-only MSI tests passed with NCQ both
disabled and enabled. The first filesystem-write test then reproduced the
reason for the upstream quirk: with MSI and queue depth 32, queued writes timed
out in three 30-second waves and forced three SATA link resets before the guard
aborted `mkfs.ext4`. MSI plus NCQ is therefore rejected as a production or
performance fix. APFS was never mounted, writes were confined to the explicit
disposable partition, and the internal disk was read-only again after the
probe. Nothing has been installed as a Linux system on the internal disk.

The current next step is storage-only and does not use the MSI patch: rebuild a
stock Linux `7.1.3` legacy-INTx appliance after binding its guard to a newly
approved scratch partition. It will split filesystem flush latency into time
before ATA command issue and time from ATA issue to completion. Component,
analyzer, and synthetic filesystem tests pass, but the revised appliance has
not had its required complete build and virtual QA. No USB has been provisioned
and the current Big Sur plus Windows layout has no disposable scratch
partition. NVIDIA work is deferred until storage is usable.

See [the public findings](findings.md) for the decision record and
[the test protocol](test-protocol.md) for the bounded, non-destructive
validation procedure.

### Storage status

The generic tuning and Apple-driver comparison phases are complete. Big Sur
`11.7.11` is installed on the first target and is cool and responsive in
ordinary use. The internal-APFS macOS probe measured mean `fsync()` latency of
1.134 ms and mean `F_FULLFSYNC` latency of 6.863 ms across 12 one-mebibyte
writes. A cold-boot repeat measured 1.107 ms and 13.082 ms respectively, with
no workload intentionally running besides the probe. Strict persistence is
therefore fast on macOS, reopening a narrow Linux AHCI/libata investigation.

The authenticated Linux `7.1.3` appliance completed its physical stock-kernel
baseline, confirming legacy INTx on the real controller. A light raw
legacy-INTx write/flush probe passed, but the heavier **ext4-on-dm-crypt**
stack exposed repeated roughly 1.1-second flush tails without ATA faults.
**btrfs on LUKS2** (Omarchy 4 daily root, 2026-08-19) did not enter that
userspace tax (64×1 MiB `fdatasync` median 8.4 ms). That does not close
the AHCI `FLUSH_EXT` investigation.

The modified read-only MSI stages passed with non-NCQ and with bounded NCQ
reads, but the MSI-plus-NCQ filesystem-write stage failed with queued-write
timeouts and link resets. This validates the existing upstream no-MSI quirk
for writes on this exact machine.

The queue-depth-1 MSI-plus-forced-non-NCQ branch was prepared but its second
deterministic build was canceled, its first output no longer exists, and no
physical run occurred. It is not the next experiment. Storage-only work
resumed with a lower-risk, traced stock legacy run that distinguishes libata
queue delay from actual `FLUSH CACHE EXT` execution. A historical artifact
passed deterministic build and host-side guard QA. The tightened replacement
must be rebuilt and revalidated; scratch creation, USB provisioning, and the
physical run remain separate user-present checkpoints.
