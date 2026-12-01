# Release

## Host

### macOS

The `ioscpy` binary is distributed through a Homebrew tap:

```bash
brew install lautarovculic/ioscpy/ioscpy
```

The formula builds from source and installs libimobiledevice, which provides the USB
tools required by the transport.

### Linux

Build and install from a full clone with `./install.sh` (deps, `make host-release`,
install to `/usr/local/bin` or `--prefix`). Manual steps match `README.md` (Linux
section): distro packages for libimobiledevice, usbmuxd, and the Wayland/X11 build
libs, then `make host-release` and `make install-host`.

### Windows

There is no prebuilt installer yet. From a clone, `cd host && cargo build --release`
produces `host/target/release/ioscpy.exe`. USB tooling is the same stack other iOS
tools use; ioscpy does not replace drivers.

`cargo install` from the `host/` crate is available on all host platforms as a
developer fallback.

## Device (iOS)

The device package is distributed through a Sileo or Zebra repository. A user adds the
repository and installs ioscpy from the package manager, without requiring SSH. The
build produces one combined `.deb` per layout (rootless, rootful, roothide). The build
commands are documented in `device/packaging/README.md`.

`make release` builds the host plus rootless and rootful device packages. For roothide,
use `make release-all` (requires the roothide Theos fork — see `Makefile` and
`docs/jailbreak-compatibility.md`).

## Versioning

Version numbers are semantic and tracked per component (host, daemon, tweak,
protocol). The protocol version governs compatibility: a matching major version is
required, and a minor mismatch is permitted only when capability negotiation succeeds.
The current protocol version is 4.