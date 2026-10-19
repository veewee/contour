# Contour

Contour is a code review viewer for your own machine. This repository holds the Mac app for each release and these installation notes; the code lives elsewhere. Read access to this repository is all you need.

## Requirements

- A Mac with Apple Silicon or Intel.
- git, as most developers have it already (Xcode or the Command Line Tools, Homebrew, ...). Contour picks the one your terminal uses.
- For the story and PicAIsso: Claude Code installed and logged in, an Anthropic API key, or an Anthropic-compatible router. Without one, Contour still shows the map, the diff and the tests.

## Install

1. Open the [latest release](../../releases/latest) and download the DMG for your Mac: `arm64` for Apple Silicon, `x64` for Intel.
2. Open the DMG and drag Contour to Applications.
3. Open Contour from Applications. The app is signed, but not by Apple yet, so macOS stops it the first time and says it cannot verify the app. Click Done, open System Settings, Privacy & Security, click Open Anyway next to the line about Contour and confirm. Contour then opens, and opens normally from then on.
   - If macOS says the app is damaged instead, which older versions did, run this once in Terminal and open it again:

     ```
     xattr -cr /Applications/Contour.app
     ```

## First start

- Contour asks for your admin password once, to put the `contour` command in `/usr/local/bin`. If you decline, it uses `~/.contour/bin` instead, and Settings, Command line shows the line to add to your shell profile.
- A welcome screen opens with three steps:
  1. Your projects: the folder that holds your checkouts, `~/Projects` unless you choose another. It says how many git repositories it finds there.
  2. AI for the story and PicAIsso: Claude Code on this computer (the `claude` you installed, on your own login; offered when Contour finds it), an Anthropic API key, a custom router with its address and token, or without AI for now. Press Test connection to check it. Keys and tokens are kept in the macOS Keychain.
  3. The command line and your agent: whether the `contour` command is installed, and Install the skill, which does what `contour skills install` does.

  Get started saves your choices and opens the projects; Skip for now saves nothing. The welcome screen shows once. Everything on it can be changed later in Settings, where the data folder (`~/.contour`) and the port (4177, or the next free one) are too.

## The contour command and your agent

Check that the command is there and install the review skill for your agent:

```
contour help
contour skills install
```

Then ask your agent to review a pull or merge request in Contour, for example by pasting its link. The skill starts the analysis, answers your comments in Contour and can fix what you ask for in a thread. It commits locally and only pushes after you say yes in a comment.

`contour review` starts the app when it is not running.

## Day to day

- Closing the window keeps Contour running in the menu bar, so the command and your agent keep working. Quit from the menu bar icon.
- Updates: Contour checks this repository at start and once a day and shows a new version in the menu bar and in Settings, Updates, with its release notes. It uses your `gh` login when you have one, otherwise a GitHub token with read access to this repository that you save there (a fine-grained token with Contents read-only on this repository, or a classic token with `repo`); Settings, Updates says which one it uses. Click Download: the DMG for your Mac goes to Downloads and is checked against the release's checksums. Quit Contour, open the DMG and drag Contour to Applications to replace the old one. Your settings, keys, reviews and the `contour` command stay. A version downloaded this way opens without the Open Anyway step.
- If Settings says after an update that it could not open a key saved in the Keychain, paste the key again and save.

## Contour in Docker as well

The app and the Docker launcher both keep reviews in `~/.contour`, so the app shows the reviews you already have. Do not run both at the same time: stop Docker first with `contour stop`. If the Docker launcher's `contour` comes first on your PATH, Settings, Command line says so and shows how to put the app's command first.

To go back to Docker: Settings, Command line, Remove from PATH; quit Contour from the menu bar; move it to the Trash; then start the launcher with `contour` again.

## Windows and Linux

The releases here hold the Mac app. The app also builds for Windows and Linux, but those builds are not attached here yet; ask Toon if you need one.

On Windows, run `Contour-<version>-win-x64.exe`. It installs Contour for you alone, without an admin prompt, and puts the `contour` command on your Path; open a new terminal to use it. The installer is not signed yet, so Windows SmartScreen warns about it: click More info, then Run anyway. You need Git for Windows, and for Claude Code on this computer, its native installer (`claude.exe`).

On Linux, install the deb with `sudo apt install ./Contour-<version>-linux-amd64.deb` (`-linux-arm64.deb` on arm64), or unpack the tar.gz anywhere and run `contour-desktop` in it. Contour puts the `contour` command in `~/.local/bin`; log in again if that folder was not on your PATH yet. Keys are kept with your desktop keyring (GNOME Keyring or KWallet); without one, Contour keeps none. Without a tray, as on GNOME without an extension, starting Contour again opens its window, and `contour stop` quits it.

## Questions and problems

Ask Toon Verwerft.
