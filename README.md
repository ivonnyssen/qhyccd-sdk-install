# Install QHYCCD SDK

GitHub Action to install [QHYCCD SDK](https://www.qhyccd.com) on Linux, Windows, and macOS.

## Usage

```yaml
- uses: ivonnyssen/qhyccd-sdk-install@v3
  with:
    version: "26.06.04"
```

### With caching disabled

```yaml
- uses: ivonnyssen/qhyccd-sdk-install@v3
  with:
    version: "26.06.04"
    cache: false
```

## Inputs

| Name | Description | Default |
|------|-------------|---------|
| `version` | QHYCCD SDK version to install (required) | - |
| `cache` | Enable caching of downloaded files | `true` |
| `install` | Linux install mode: `system` (copy into `/usr/local` + `ldconfig`, needs sudo) or `env` (sudo-free; exports `QHYCCD_SDK_DIR`). Ignored on Windows/macOS. | `system` |

## Features

- **Both packaging schemes**: Supports both the legacy SDK packaging (versions up to `25.x`) and the new packaging introduced in `26.06.04`. The correct download URL, archive name, extension, and install method are selected automatically from the requested version.
- **Automatic PATH Configuration**: On Windows and macOS, the SDK binaries are automatically added to `PATH`, so you can use them immediately in subsequent steps without manual configuration.
- **Smart Caching**: Optional caching of downloaded SDK files to speed up workflow runs.
- **Cross-Platform**: Handles platform-specific installation differences automatically.

## Supported Platforms

- Linux (x64) - Installs SDK to system paths (`/usr/local/lib`, `/usr/local/include`, udev rules, firmware) and refreshes the linker cache
- Linux (ARM64 / aarch64) - Same system installation as x64
- Windows (x64) - Extracts SDK and automatically adds the `x64` directory to `PATH`
- macOS (Intel/Apple Silicon) - Extracts SDK and automatically adds the package directory to `PATH`

## Sudo-free Linux install (`install: env`)

The default Linux install copies the SDK into `/usr/local` and runs `ldconfig`,
both of which need root. On an **unprivileged runner** — for example a sudo-less
self-hosted runner that deliberately gives its job user no root, so that
dependency build scripts cannot escalate — that copy is not possible.

Set `install: env` to install without sudo:

```yaml
- uses: ivonnyssen/qhyccd-sdk-install@v4
  with:
    version: "26.06.04"
    install: env

- name: Build (links libqhyccd.a from $QHYCCD_SDK_DIR)
  run: cargo build --release   # your build reads QHYCCD_SDK_DIR
```

In `env` mode the action extracts the SDK under the workspace, runs **no**
`sudo cp` and **no** `ldconfig`, and exports `QHYCCD_SDK_DIR` (the directory
holding `libqhyccd.a`, e.g. `…/usr/local/lib`) to `$GITHUB_ENV`. Your build must
read that variable and add it to the linker search path. Because the SDK is
linked **statically** (against `libqhyccd.a`), nothing else from the package is
needed at build time — no `.so` runtime chain, no udev rules, no `ldconfig`, and
no `LD_LIBRARY_PATH`. (`env` mode therefore does **not** provision udev rules or
firmware, so it is for build/CI and simulator testing, not for talking to real
QHYCCD hardware on that runner.)

This is Linux-only. Windows and macOS already extract the SDK and add it to
`PATH` without sudo, so `install` is ignored there.

## Packaging Notes

Starting with `26.06.04`, QHYCCD changed how the SDK is packaged. This action handles the differences transparently, but a few behaviors are worth knowing about:

- **Linux**: The new packages no longer ship an `install.sh`. The action reproduces the original installation (copying the staged tree into `/` and running `ldconfig`), preserving the `libqhyccd.so` → `libqhyccd.so.20` → `libqhyccd.so.<version>` symlink chain that consumers such as INDI rely on. Older packages that still contain `install.sh` are installed by running it.
- **Windows**: The new package is **x64-only** and no longer bundles the auxiliary runtime DLLs (`ftd2xx.dll`, `msvcp90.dll`, `msvcr90.dll`, `tbb.dll`, `winusb.dll`) that the legacy `WinMix` package included. If your build relied on those being on `PATH`, provide them separately.
- **macOS**: The dylibs moved from a top-level `thirdPartyDepend/` folder into `usr/local/lib/`. The action continues to extract the package and add it to `PATH`.

## How version selection works

The action treats versions `>= 26.06.04` as the new packaging scheme and earlier versions as the legacy scheme. The version you pass must match the QHYCCD SDK release format (`YY.MM.DD`, e.g. `25.09.29` or `26.06.04`). If a download URL cannot be found, the step fails with the URL it tried, which makes upstream changes easy to diagnose.

## Local Testing with act

This action works with [act](https://github.com/nektos/act) for local testing (Linux jobs only). The cache steps fail gracefully in act (since act doesn't support GitHub's cache actions), but the SDK will still download and install correctly. You can leave caching enabled - the action will simply skip cache operations and download the SDK directly.

Alternatively, you can explicitly disable caching when testing locally:

```yaml
- uses: ivonnyssen/qhyccd-sdk-install@v3
  with:
    version: "26.06.04"
    cache: false
```

## Example Workflow

```yaml
name: Test with QHYCCD SDK

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - name: Install QHYCCD SDK
        uses: ivonnyssen/qhyccd-sdk-install@v3
        with:
          version: "26.06.04"

      - name: Build project
        run: |
          # Your build commands here
          make build
```

## Version Format

The version should match the QHYCCD SDK release format (e.g. `25.09.29` or `26.06.04`).
