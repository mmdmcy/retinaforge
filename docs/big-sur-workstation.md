# Native Big Sur workstation


Keep Big Sur as the stable host. Use MacPorts for maintained packages, compile
compatibility builds when needed, and treat Linux as a narrow service boundary
rather than the default desktop.

Start here:

- [`macos/README.md`](../macos/README.md)
- [`macos/docs/modern-workstation-plan.md`](../macos/docs/modern-workstation-plan.md)
- [`macos/docs/go-1.26.5-validation.md`](../macos/docs/go-1.26.5-validation.md)
- [`macos/patches/go-1.26.5-big-sur.patch`](../macos/patches/go-1.26.5-big-sur.patch)

```bash
sudo ./macos/scripts/bootstrap-big-sur-dev.sh
./macos/scripts/build-go-1.26.5-big-sur.sh
```

MacOS workstation material under `macos/` is BSD-3-Clause. The Go patch applies
to upstream Go source under Go's own BSD-style license.
