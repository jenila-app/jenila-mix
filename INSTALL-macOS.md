# Installing Jenila Mix on macOS

Jenila Mix is free.

## 1. Download and copy

1. Open the **[latest release](https://github.com/jenila-app/jenila-mix/releases/latest)** and download
   `jenila-mix-<version>-macos-arm64.dmg`.
2. Open the downloaded file.
3. Drag **Jenila Mix** onto the **Applications** folder.
4. Eject the "Jenila Mix" disk in the Finder sidebar.

## 2. Open

Open **Jenila Mix** from Applications. macOS checks it once and asks you to
confirm that you want to open an application downloaded from the internet:
click **Open**.

## Verify the download (optional)

Each release lists the SHA-256 checksum of the disk image in `SHA256SUMS.txt`:

```sh
shasum -a 256 ~/Downloads/jenila-mix-*-macos-arm64.dmg
```

The value must match the one published with the release.

## First use

- Jenila Mix asks for access to the music folders you add; it never uploads them.
- The first launch shows a short welcome tour (Performance, Studio and Music
  modes). Replay it from **Settings › About**.
- The AI models download by themselves at the first launch, once, from
  Hugging Face, and are checked before use. Stem separation and the neural
  beat and key analysis need them; until they are in, stems are unavailable
  and the analysis is simpler. **Settings › Analysis** shows their progress
  and each model's licence.

## Updating

Download the new version and replace the application in Applications. Your
library, settings and analysis are kept.

## Uninstalling

Move Jenila Mix from Applications to the Bin. Its data is in
`~/Library/Containers/com.jenila.mix`; delete that folder to remove it too.
