# Install

Download the app from the [latest release](https://github.com/veewee/contour/releases/latest). Contour needs a Mac with Apple Silicon or Intel, Windows 10 or 11 on x64, or Linux on x64 or arm64, and git, as most developers have it already (Xcode or the Command Line Tools, Homebrew, and so on). Contour picks the git your terminal uses.

For the story and the proposed comments you also need Claude Code installed and logged in, an Anthropic API key, or an Anthropic compatible router. Without one, Contour still shows the map, the diff and the tests.

## macOS

1. Download the DMG for your Mac: `arm64` for Apple Silicon, `x64` for Intel.
2. Open the DMG and drag Contour to Applications.
3. Open Contour from Applications. The app is signed, but not by Apple yet, so macOS stops it the first time and says it cannot verify the app. Click Done, open System Settings, Privacy & Security, click Open Anyway next to the line about Contour and confirm. Contour then opens, and opens normally from then on. If it still does not open, see [Troubleshooting](troubleshooting.md).

If macOS says the app is damaged instead, which older versions did, run this once in Terminal and open it again:

```
xattr -cr /Applications/Contour.app
```

## Windows

Download `Contour-<version>-win-x64.exe` and run it. It installs Contour for you alone, without an admin prompt, and puts the `contour` command on your Path. Open a new terminal to use it.

The installer is not signed yet, so Windows SmartScreen warns about it: click More info, then Run anyway. You need Git for Windows, and for Claude Code on this computer, its native installer (`claude.exe`).

You can also install Contour from the [Microsoft Store](https://apps.microsoft.com/detail/9NJC0NH8TH09). That version is signed, so SmartScreen does not warn, and the Store updates it, though it can be a few releases behind the installer. The `contour` command works there too, in a new terminal. Install one of the two: uninstall the other first, because both open the `contour://` links.

The Windows app is newer and less tested than the Mac app. If you run into something, open an [issue](https://github.com/veewee/contour/issues).

## Linux

Download the deb or the tar.gz for your processor. Install the deb with `sudo apt install ./Contour-<version>-linux-amd64.deb` (`-linux-arm64.deb` on arm64), or unpack the tar.gz anywhere and run `contour-desktop` in it.

Contour puts the `contour` command in `~/.local/bin`. Log in again if that folder was not on your PATH yet. Keys are kept with your desktop keyring (GNOME Keyring or KWallet), and without one Contour keeps none. Without a tray, as on GNOME without an extension, starting Contour again opens its window, and `contour stop` quits it.

The Linux app is newer and less tested than the Mac app. If you run into something, open an [issue](https://github.com/veewee/contour/issues).

## Updates

Contour checks this repository for a newer version at start and once a day, and shows it in the menu bar and in [Settings, Updates](settings.md#updates), with its release notes. Click Download: the download for your system goes to Downloads and is checked against the release's checksums.

- On a Mac, quit Contour, open the DMG and drag Contour to Applications to replace the old one.
- On Windows, quit Contour and run the new installer.
- On Linux, download the same kind of file you installed from: install the new deb the same way, or unpack the new tar.gz over the old folder.

Your settings, keys, reviews and the `contour` command stay. A version downloaded this way opens without the Open Anyway step.

If Settings says after an update that it could not open a key saved in the Keychain, paste the key again and save.

Next: [first start](first-start.md).
