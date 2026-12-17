# Troubleshooting

## macOS says the app cannot be verified

The app is signed, but not by Apple yet, so macOS stops it the first time (see also [Install](install.md#macos)). Click Done, open System Settings, Privacy & Security, click Open Anyway next to the line about Contour and confirm. If macOS says the app is damaged instead, run `xattr -cr /Applications/Contour.app` once in Terminal and open it again.

## Windows SmartScreen warns about the installer

The installer is not signed yet. Click More info, then Run anyway.

## The contour command is not found

On first start Contour offers to put the `contour` command in `/usr/local/bin`. If you declined, it is in `~/.contour/bin`, and [Settings](settings.md#command-line), Command line shows the line to add to your shell profile. On Windows open a new terminal after the installer, and on Linux log in again if `~/.local/bin` was not on your PATH yet.

## A key saved in the Keychain cannot be opened

If Settings says after an update that it could not open a key saved in the Keychain, paste the key again and save. On Linux, keys are kept with your desktop keyring (GNOME Keyring or KWallet), and without one Contour keeps none.

## No window on Linux

Without a tray, as on GNOME without an extension, starting Contour again opens its window, and `contour stop` quits it.

## A branch or commit is missing

Branches and commits are as fresh as the last `git fetch` in your checkout. Press Fetch on the project page.

## A review has fewer facts than expected

- Without `vendor/` or `node_modules/` the review works with fewer facts about what the packages add. Install them in the project and analyse again.
- A shallow checkout has less history, and the History view says so.
- The review's limits, in its summary or with `contour show <review> limits`, list what was left out and why.

## A review failed

A failed analysis keeps its work folder in `~/.contour/work`, with its log, until the next one fails. Attach nothing from it that holds your code to an issue, and describe what the log says instead.

## The update check says the rate limit is used up

Without a token GitHub allows 60 requests an hour for each network address, so a whole office behind one address can use them up. Contour checks again later. Logging in with `gh auth login` gives the check its own limit. See [Settings, Updates](settings.md#updates).

## Coverage is not shown

`--coverage auto` takes a report only when the checkout is at the head of the review and the report is not older than the newest changed file. It says which reports it took and which it left out as too old. Run your tests again, or name the report with `--coverage <file>`. [Project configuration](project-configuration.md#reports) lists the formats and where Contour looks.

If it is not here, open an issue; [Feedback](feedback.md) says what to include.
