# Linux graphics notes


**Daily (2026-08-19):** stock Omarchy 4, Hyprland, **nouveau** owns the
internal panel at 2880×1800. Leave that boot. Wrap-up:
[`docs/source-notes/2026-08-19-omarchy-daily.md`](source-notes/2026-08-19-omarchy-daily.md).

Intel-first panel ownership is **repeatable** on this `MacBookPro11,3`
(CachyOS, 2026-08-16) but is **not** the accepted daily: EFI-stub/UKI,
`apple_gmux.force_igd=1`, then a pre-i915 `DDI_A_4_LANES` poke. Do not
port that onto Omarchy unless explicitly asked.

- [`docs/graphics/intel-first-repro.md`](graphics/intel-first-repro.md)
- [`docs/graphics/README.md`](graphics/README.md)
- Evidence (working path):
  [`docs/source-notes/2026-08-16-hsw-ddi-a-4-lanes.md`](source-notes/2026-08-16-hsw-ddi-a-4-lanes.md)
- Earlier unreproduced positive (2026-08-01):
  [`docs/source-notes/2026-08-01-intel-panel-and-display-path.md`](source-notes/2026-08-01-intel-panel-and-display-path.md)

Keep graphics evidence and AHCI/libata patch series separate even though both
tracks share this repository.
