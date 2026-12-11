# Target and tracks

One open repository for the Late-2013 15-inch Retina MacBook Pro configuration
that is actually being tested. 

| Component | Tested target |
| --- | --- |
| Apple model identifier | `MacBookPro11,3` |
| Product | 15-inch Retina MacBook Pro, Late 2013 |
| CPU | Intel Core i7-4960HQ |
| Memory | 16 GB DDR3L |
| Graphics | Intel Iris Pro and NVIDIA GeForce GT 750M |
| Internal storage | 1 TB `APPLE SSD SM1024F`, firmware `UXM6JA1Q` |
| Storage controller | Apple/Samsung PCIe AHCI, PCI ID `144d:1600` |
| Known-good host OS | macOS Big Sur `11.7.11` |

Results must not be generalized to every 2013 MacBook Pro, every
`MacBookPro11,x` variant, every Apple SSD, or every related AHCI identifier.

## Tracks In This Repository

| Track | Status | Where |
| --- | --- | --- |
| Native Big Sur workstation | Working baseline | [`macos/`](../macos/README.md) |
| Linux AHCI / SM1024F storage latency | AHCI `FLUSH_EXT` still open; **daily root is LUKS2+btrfs** (2026-08-19 userspace `fdatasync` ~8 ms). Do not use ext4-on-dm-crypt. | `docs/findings.md`, [`docs/source-notes/2026-08-19-omarchy-luks-btrfs-sync.md`](source-notes/2026-08-19-omarchy-luks-btrfs-sync.md), `docs/`, `scripts/`, `patches/`, `tools/` |
| Linux Intel-first graphics / GMUX | **Proven on CachyOS (2026-08-16)** — `force_igd` + DDI A 4-lane poke gives `i915drmfb` 2880×1800. **Not the daily boot.** Daily Linux is **stock Omarchy 4 / nouveau lid** (2026-08-19). Do not port Intel. Big Sur–style switching is not a Linux target on this mux. | Daily: [`docs/source-notes/2026-08-19-omarchy-daily.md`](source-notes/2026-08-19-omarchy-daily.md), [`docs/graphics/omarchy.md`](graphics/omarchy.md). Archived Intel: [`docs/graphics/intel-first-repro.md`](graphics/intel-first-repro.md), [`docs/source-notes/2026-08-16-hsw-ddi-a-4-lanes.md`](source-notes/2026-08-16-hsw-ddi-a-4-lanes.md) |
| Linux tray plate (`MacBookPro11,3`) | Tray jewel + plate: Intel lid status, sleep/wake/run-on-750M (`OFF`/`ON` + `DRI_PRIME=1`; no mux hops). | [`apps/mbp-panel/`](../apps/mbp-panel/README.md), [`docs/graphics/max-value-and-omarchy.md`](graphics/max-value-and-omarchy.md), [`docs/graphics/gaming-and-retina.md`](graphics/gaming-and-retina.md) |
| Windows Intel-first / GMUX | Archived evidence; no further implementation work | [`docs/archive/windows/`](archive/windows/README.md) |

Private captures, recovery media, raw traces, and build outputs
stay out of Git under the local RetinaForge `local-only/` hub.
