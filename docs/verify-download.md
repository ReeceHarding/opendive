# Verify your download

Each [GitHub release](https://github.com/elreco/opendive/releases/latest) publishes its installers next to a `SHA256SUMS` file. Download the installer and `SHA256SUMS` from the same release page.

## 1. Find the exact filename

In `SHA256SUMS`, each line has a 64-character digest, two spaces, then the asset filename. Choose the line for your release and architecture:

- Windows: `win-x64` or `win-arm64`, with `-Setup.exe` or `.zip`.
- macOS: `mac-arm64` for Apple silicon or `mac-x64` for Intel, with `.dmg` or `.zip`.
- Linux: `linux-x64` or `linux-arm64`, with `.AppImage` or `.tar.gz`.

The filename uses the release version without the leading `v` from the tag. In the commands below, replace `VERSION` and the platform suffix with the exact filename you downloaded. Keep the quotes around the path, especially if the filename or folder contains spaces.

## 2. Check the digest

Windows, PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath "$HOME\Downloads\OpenDive-VERSION-win-x64-Setup.exe"
```

macOS, Terminal:

```sh
shasum -a 256 "$HOME/Downloads/OpenDive-VERSION-mac-arm64.dmg"
```

Linux, terminal:

```sh
sha256sum "$HOME/Downloads/OpenDive-VERSION-linux-x64.AppImage"
```

## 3. Compare the value

Compare the printed digest with the digest on the matching line in `SHA256SUMS`. PowerShell prints uppercase letters, so compare without regard to case. Make sure the filename matches exactly, including architecture and file type.

If the values match, the file matches the published release asset. A matching checksum checks file integrity and does not establish a signing identity.

If the values differ, leave the downloaded file unopened. Delete it and download it again from the same release, or try another network and check again.
