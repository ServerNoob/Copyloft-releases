# Copyloft

A clipboard history for Windows 11 that you can search, that survives restarts, and that syncs with your phone without an account.

- Everything you copy is kept: text, links, images, files and colors, even after a restart
- Search as you type, including text inside screenshots and photos
- Pin anything, or save named snippets you can edit and find by name
- Opens where you're typing, like the Windows clipboard panel, and can take over Win + V
- Phone sync: scan a QR code and your phone's browser shows your history. No account, no cloud

## Download

1. Go to the [latest release](https://github.com/ServerNoob/Copyloft-releases/releases/latest).
2. Under **Assets**, download `Copyloft-<version>.zip` (not the `-update.zip`, which is what Copyloft uses to update itself).
3. Right-click the zip, choose **Extract All**, and put the `Copyloft` folder somewhere you own, like Documents.
4. Open `Copyloft.exe`. It lives in the notification area. To have it start when you sign in, turn on **Start with Windows** in its tray menu.

## Requirements

- Windows 10 (version 2004 or later) or Windows 11, 64-bit
- [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) and [ASP.NET Core 10 Runtime](https://dotnet.microsoft.com/download/dotnet/10.0). Windows offers to install them the first time you open Copyloft if they're missing.

## Using it

Open Copyloft with **Win + Alt + V** (you can pick another shortcut in Settings), or turn on **Settings › Open with Win + V** to use it instead of the Windows clipboard panel.

| Key | Action |
|---|---|
| Type | Search |
| ↑ ↓ | Move selection |
| Enter | Paste into the app you came from |
| Shift + Enter | Paste without formatting |
| Ctrl + 1…9 | Paste the 1st…9th item |
| Ctrl + P | Pin or unpin |
| F2 | Edit as a named snippet |
| Ctrl + N | New snippet |
| Del | Delete |
| Esc | Close |

Search tips: partial words match (`quart rep` finds "quarterly report"), accents don't matter, and you can filter with `is:image`, `is:link`, `is:text`, `is:file`, `is:color`, `is:pinned` or `app:chrome`.

## Phone sync

Turn it on in **Settings › Phone sync** and scan the QR code with your phone's camera. From your phone you can search your history, copy from it, pin and delete items, and send text and photos to your PC.

- Your phone talks to your PC directly over your Wi-Fi. Nothing goes through the internet.
- Only phones you've paired with the QR code can connect. **Reset pairing** signs every phone out.
- Traffic on your network isn't encrypted, so use phone sync on networks you trust, like home Wi-Fi. When Windows asks about the firewall, allow **Private networks** only.

## Privacy

- Your history is stored only on your PC, in `%LOCALAPPDATA%\Copyloft`.
- Passwords and other copies that apps mark as private are never recorded, and common password managers are ignored by default.
- Pause capture any time from the tray icon.

## Updating

See what's new in each version in [CHANGELOG.md](CHANGELOG.md), or on the [releases page](https://github.com/ServerNoob/Copyloft-releases/releases).

Copyloft checks for new versions once a day and lets you know. Click **Update now** and it restarts on the new version. You can also go to **Settings › Updates** to check now, turn automatic checks off, or use **Install from file…** with a zip downloaded from this page. Your history and settings are kept.

## Good to know

- Windows doesn't let Copyloft paste into apps running as administrator. The item is still copied; press Ctrl + V yourself.
- Reading text in images needs a Windows language with OCR support (English is included).

## License

Copyloft is free to use. See [LICENSE.txt](LICENSE.txt). It includes open-source components under their own licenses; see `THIRD-PARTY-NOTICES.txt` in the download.

Found a problem? [Open an issue](https://github.com/ServerNoob/Copyloft-releases/issues).
