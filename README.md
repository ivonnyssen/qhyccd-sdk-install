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
