# Moniturbate

Moniturbate is a desktop app for Windows and Linux that monitors public live streams and records them automatically when they go live.

- Website: https://moniturbate.com
- Downloads: [Releases](https://github.com/jeremy685/moniturbate/releases)
- Latest release: [Moniturbate 3.4.3](https://github.com/jeremy685/moniturbate/releases/latest)

This repository hosts the official release builds only. The source code is not published here.

## Install

### Windows

1. Download `Moniturbate-Setup-<version>.zip` from the [latest release](https://github.com/jeremy685/moniturbate/releases/latest).
2. Extract the zip.
3. Run the installer inside it and follow the setup steps.

### Linux

**AppImage**

```bash
chmod +x Moniturbate-<version>-linux-x86_64.AppImage
./Moniturbate-<version>-linux-x86_64.AppImage
```

If the AppImage does not start because FUSE is missing, install `libfuse2` (Debian/Ubuntu) or run it with `--appimage-extract-and-run`.

**tar.gz**

```bash
tar -xzf Moniturbate-<version>-linux-x64.tar.gz
cd Moniturbate-<version>-linux-x64   # or the folder the archive creates
./moniturbate
```

## Verify your download

Each release includes a `SHA256SUMS` file. Download it into the same folder as the files you downloaded, then run:

```bash
sha256sum -c SHA256SUMS
```

On Windows (PowerShell):

```powershell
Get-FileHash .\Moniturbate-Setup-<version>.zip -Algorithm SHA256
```

Compare the printed hash with the matching line in `SHA256SUMS`.

## License

Moniturbate is proprietary software. See [LICENSE](LICENSE).
