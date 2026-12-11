# RetinaForge

Research workbench for one laptop model, the Late 2013 15-inch MacBook Pro (`MacBookPro11,3`): Linux storage latency, Linux graphics, and a macOS Big Sur workstation. Notes, scripts and patches, with the evidence for each claim.

Results apply to that model and its storage controller only. They are not general claims about other Macs, Apple SSDs or AHCI controllers.


## Layout

- `macos/`: The Big Sur workstation: bootstrap and build scripts, the Go patch for Big Sur, and its docs (BSD-3-Clause).
- `scripts/`: Capture, build and probe scripts for the Linux storage work.
- `patches/`: Diagnostic, proposed and validated kernel patches, each with its status.
- `apps/mbp-panel/`: A Linux tray panel for the lid display and the 750M GPU run mode.
- `tools/`: Probes, such as the `fdatasync` latency probe.
- `docs/`: [Target and tracks](docs/target-and-tracks.md), [Linux storage](docs/linux-storage.md), [Linux graphics](docs/linux-graphics.md), [Big Sur workstation](docs/big-sur-workstation.md), [publication and safety](docs/publication-and-safety.md), plus the findings, test protocol and roadmaps.


## Status

| Check                                  | Linux | macOS |
|----------------------------------------|-------|-------|
| `bash -n` on all 58 shell scripts      | Y     | N     |
| Python syntax, all 15 Python files     | Y     | N     |
| `shellcheck`                           | N     | N     |
| Kernel builds and physical probes      | N     | N     |

N: not run for this table. The physical test results are in [docs/findings.md](docs/findings.md).


## Use

Start with [docs/target-and-tracks.md](docs/target-and-tracks.md) to see which track is current, then the track's own page. The Big Sur bootstrap is:

```sh
sudo ./macos/scripts/bootstrap-big-sur-dev.sh
./macos/scripts/build-go-1.26.5-big-sur.sh
```

Read the header of each script before running it. The safety rules are in [docs/publication-and-safety.md](docs/publication-and-safety.md).


## Build

The repository holds scripts and patches, not one build. The Big Sur Go build is in the block above. The Linux appliance and kernel builds are in [docs/linux-storage.md](docs/linux-storage.md) and [docs/native-readonly-baseline.md](docs/native-readonly-baseline.md).


## License

- Linux storage and kernel material at the repository root: GPL-2.0.
- [`macos/`](macos/): BSD-3-Clause, see [`macos/LICENSE`](macos/LICENSE).
- Third-party sources (Linux, Go) stay under their upstream licenses.
