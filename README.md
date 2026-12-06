# UxPlay for Windows

Unofficial Windows x64 builds of the official [UxPlay](https://github.com/FDH2/UxPlay) project, compiled directly from upstream source using GitHub Actions.

UxPlay is a free and open-source AirPlay receiver that allows Apple devices to mirror their screens and stream audio to Windows, Linux and other supported platforms.

This repository provides Windows builds without requiring users to manually install a compiler or configure a development environment.

## Features

- Free and open-source AirPlay receiver
- Windows x64 support
- Wireless screen mirroring
- AirPlay audio streaming
- Bundled GStreamer runtime dependencies
- Simple batch-file launcher
- No modifications to the upstream UxPlay source
- Automated builds using GitHub Actions
- Version-selectable builds
- Optional legacy Bonjour support
- SHA-256 checksums for release downloads

## Downloads

Precompiled builds are available in the repository's **Releases** section when published.

Temporary development builds are available as artifacts in the **Actions** tab.

Actions artifacts are retained for 90 days and require a GitHub account to download. Published release assets do not automatically expire.

## System requirements

- Windows 10 or Windows 11 (64-bit)
- An Intel or AMD x64 processor
- A compatible Apple device
- Both devices connected to the same local network
- Bonjour runtime for builds using legacy Bonjour discovery

## Installation

1. Download the Windows x64 ZIP from Releases or Actions.
2. Extract the entire ZIP to a folder of your choice.
3. Install the Bonjour runtime if required by your build.
4. Double-click `Start-UxPlay.bat`.
5. Allow UxPlay through Windows Firewall on private networks.
6. Open Screen Mirroring on your Apple device.
7. Select **Windows AirPlay**.

No MSYS2 or compiler installation should be required on the destination Windows device.

## Bonjour compatibility

UxPlay versions before v1.74 use legacy Bonjour-based service discovery.

The upstream v1.74 development version introduces internal mDNS discovery, which is intended to remove the Bonjour dependency.

| UxPlay version | Discovery method | Bonjour required |
|----------------|------------------|------------------|
| v1.73.7 | Legacy Bonjour | Yes |
| v1.74 onwards (planned) | Internal mDNS | No |

Internal mDNS support is subject to upstream release changes and has not yet been validated by this repository.

## Authentication

Authentication is disabled by default in the included launcher.

This is intentional because PIN authentication may fail with some Apple clients.

Only run the receiver on a trusted private network.

To configure authentication, edit `Start-UxPlay.bat` and modify the UxPlay launch arguments.

Refer to the upstream documentation for supported password and PIN authentication options.

## Customisation

The included launcher starts UxPlay using:

    uxplay.exe -n "Windows AirPlay"

You can edit `Start-UxPlay.bat` to change the receiver name, display settings, resolution and other options.

For a complete list of supported arguments, refer to:

https://github.com/FDH2/UxPlay

## Building from source

All Windows builds are produced using GitHub Actions.

No local build environment is required.

To create a build:

1. Open the **Actions** tab.
2. Select **Build official UxPlay for Windows**.
3. Click **Run workflow**.
4. Enter the desired official upstream release tag.
5. Enable legacy Bonjour if required by the selected version.
6. Optionally enable draft release creation.
7. Run the workflow.

Only repository users with the appropriate write permissions can manually trigger builds.

Other users can fork this repository and run the workflow in their own repository.

### Workflow inputs

| Input | Description | Default |
|-------|-------------|---------|
| version | Official upstream release tag | v1.73.7 |
| bonjour | Enable legacy Bonjour support | true |
| publish | Create a draft GitHub Release | false |

### Example configurations

| Version | Legacy Bonjour | Create draft release |
|---------|----------------|----------------------|
| v1.73.7 | Enabled | Optional |
| v1.74 (when released) | Disabled | Optional |
| Development branch | Depends on upstream | Disabled |

### Build environment

- GitHub Actions Windows runner
- Windows Server 2025
- MSYS2 UCRT64
- GCC / MinGW-w64
- CMake
- Ninja
- OpenSSL
- libplist
- GStreamer
- vcpkg mDNSResponder (legacy Bonjour builds)

## Release process

When the release option is enabled, the workflow:

1. Compiles the selected upstream UxPlay version.
2. Packages the Windows executable and runtime dependencies.
3. Uploads the build as an Actions artifact.
4. Creates a versioned release ZIP.
5. Generates a SHA-256 checksum.
6. Creates a draft GitHub Release.

Draft releases allow the maintainer to test the build and review redistribution requirements before publishing.

Existing releases are not automatically overwritten.

## Updating UxPlay

New UxPlay versions can be built by entering the corresponding upstream release tag when running the workflow.

There is no need to fork or manually merge the upstream UxPlay source.

Official upstream releases:

https://github.com/FDH2/UxPlay/releases

Build requirements may change between upstream versions. Workflow adjustments may occasionally be required.

## Package contents

Each build includes:

    bin/
        uxplay.exe
        Runtime DLLs
    lib/
        gstreamer-1.0/
    libexec/
        gstreamer-1.0/
    share/
    Start-UxPlay.bat
    upstream-source.zip
    upstream-commit.txt
    dependencies.txt

The upstream source archive contains the UxPlay source used for compilation.

The commit and dependency files record build provenance and installed package versions.

## Verifying downloads

Published release ZIPs include a separate SHA-256 checksum file.

On Windows, calculate the checksum using PowerShell:

    Get-FileHash .\UxPlay-v1.73.7-Windows-x64.zip -Algorithm SHA256

On macOS:

    shasum -a 256 UxPlay-v1.73.7-Windows-x64.zip

Compare the resulting hash with the supplied `.sha256` file.

## Troubleshooting

### Receiver is not visible

- Confirm both devices are connected to the same local network.
- Check Windows Firewall settings.
- Check that Bonjour is installed and running if required.
- Ensure your network does not block multicast or isolate wireless clients.

### PIN authentication fails

Remove the `-pin` argument from the launcher.

Some clients may encounter an authentication handshake error, including:

    client_proof_len 20 invalid

Authentication is disabled in the default launcher to avoid this issue.

### Protected video does not play

DRM-protected content may not work through UxPlay.

This is a limitation of AirPlay compatibility and protected content handling.

## Licence

UxPlay is licensed under the GNU General Public License version 3 (GPL-3.0).

See the upstream repository for licence information:

https://github.com/FDH2/UxPlay

Bundled third-party dependencies remain subject to their respective licences.

Redistribution of compiled builds must comply with the applicable licence and corresponding-source requirements for UxPlay and all bundled dependencies.

## Credits

All credit for UxPlay belongs to the upstream developers and contributors.

- [Official UxPlay repository](https://github.com/FDH2/UxPlay)
- [MSYS2](https://www.msys2.org/)
- [GStreamer](https://gstreamer.freedesktop.org/)
- [GitHub Actions](https://github.com/features/actions)

This repository provides an independent Windows build workflow.

It is not affiliated with, endorsed by, or maintained by the official UxPlay developers or Apple.
