# Contour

Contour is a code review viewer for your own machine. This repository holds the Mac app for each release and these installation notes; the code lives elsewhere. Read access to this repository is all you need.

## Requirements

- A Mac with Apple Silicon or Intel.
- git, as most developers have it already (Xcode or the Command Line Tools, Homebrew, ...). Contour picks the one your terminal uses.
- For the story and PicAIsso: an Anthropic API key or an Anthropic-compatible router. Without one, Contour still shows the map, the diff and the tests.

## Install

1. Open the [latest release](../../releases/latest) and download the DMG for your Mac: `arm64` for Apple Silicon, `x64` for Intel.
2. Open the DMG and drag Contour to Applications.
3. Open Contour from Applications. The app is not signed by Apple yet, so macOS stops it the first time:
   - If macOS says it cannot verify the app, open System Settings, Privacy & Security, and click Open Anyway.
   - If macOS says the app is damaged, run this once in Terminal and open it again:

     ```
     xattr -cr /Applications/Contour.app
     ```

## First start

- Contour asks for your admin password once, to put the `contour` command in `/usr/local/bin`. If you decline, it uses `~/.contour/bin` instead, and Settings, Command line shows the line to add to your shell profile.
- Settings opens with the defaults: projects folder `~/Projects`, data folder `~/.contour`, port 4177 (the next free one when 4177 is taken). Change the projects folder if your checkouts live elsewhere.
- Settings, AI: switch the story and PicAIsso on or off, then pick a provider:
  - Anthropic (Claude): paste your API key.
  - Custom router (Anthropic-compatible): the router's address and token, and the model names your router expects.

  Press Test connection to check it. Keys and tokens are kept in the macOS Keychain.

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
- Updates: Contour checks this repository at start and once a day and shows a new version in Settings, Updates, with its release notes. It uses your `gh` login when you have one, otherwise a GitHub token with read access to this repository that you add there. Download, then drag the new version to Applications.

## Contour in Docker as well

The app and the Docker launcher both keep reviews in `~/.contour`, so the app shows the reviews you already have. Do not run both at the same time: stop Docker first with `contour stop`. If the Docker launcher's `contour` comes first on your PATH, Settings, Command line says so and shows how to put the app's command first.

To go back to Docker: Settings, Command line, Remove from PATH; quit Contour from the menu bar; move it to the Trash; then start the launcher with `contour` again.

## Questions and problems

Ask Toon Verwerft.
