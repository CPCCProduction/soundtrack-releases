# SoundTrack — downloads

Installers for **SoundTrack**, live audio measurement and SPL / noise-exposure logging
(RTA, spectrograph, SPL, OSHA and NIOSH exposure, scheduled logging, web viewer and facility dashboard).

## Install

1. Open the [latest release](https://github.com/CPCCProduction/soundtrack-releases/releases/latest).
2. Download the installer for your computer:
   - **Windows 10/11 (64-bit):** `SoundTrack-Setup-X.Y.Z.exe`
   - **Mac:** `SoundTrack-X.Y.Z-arm64.dmg` (Apple Silicon) or `SoundTrack-X.Y.Z-x64.dmg` (Intel)
3. The installers aren't code-signed yet:
   - Windows may say *"Windows protected your PC"*. Click **More info → Run anyway**.
   - macOS may refuse to open it. Right-click the app → **Open**, or allow it in **System Settings → Privacy & Security**.

ASIO, WASAPI and DirectSound (Windows) and Core Audio (Mac) inputs are supported. Nothing else needs installing.

## Updates

SoundTrack checks this page once a day and shows **Update available**.
Go to **Settings → Updates**, press **Download**, then **Restart & install**. It never updates on its own,
so logging is never interrupted, and your settings, schedule and logs are kept.
On a Mac, the update button downloads the new `.dmg` to install by hand.

## Bitfocus Companion

The Companion module (`soundtrack-meter-X.Y.Z.tgz`) is attached to releases as well. In Companion:
**Modules → Import module package**, then add a **SoundTrack** connection (port 7710).

> [!IMPORTANT]
> **On a Mac, download the Companion module with Google Chrome, not Safari.**
> Safari automatically turns the `.tgz` into a `.tar`, and Companion can't import a `.tar`.

No Chrome? Download it with Terminal instead (replace X.Y.Z with the version shown on the release):

```
curl -L -o ~/Downloads/soundtrack-meter-X.Y.Z.tgz https://github.com/CPCCProduction/soundtrack-releases/releases/latest/download/soundtrack-meter-X.Y.Z.tgz
```

Or turn off Safari → Settings → General → "Open safe files after downloading" before downloading.
