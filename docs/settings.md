# Settings

Settings is where you configure Contour itself. Open it from the app. Settings for one project live in the project, see [Project configuration](project-configuration.md). The welcome screen that asks for the first choices is described in [First start](first-start.md).

## AI

The story, the proposed comments, the History check and Conclude need an AI. You can use Claude Code or the Cursor agent on this computer (offered when Contour finds them, and used with your own login), an Anthropic API key, a custom router with its address and token, or none. Press Test connection to check it. Keys and tokens are kept in the macOS Keychain, or with your desktop keyring on Linux.

The `claude` CLI picks its credentials in this order, and Contour shows which one it found on the start screen:

1. A router or gateway: `ANTHROPIC_BASE_URL` and `ANTHROPIC_AUTH_TOKEN`.
2. An API key: `ANTHROPIC_API_KEY`.
3. A subscription token: `CLAUDE_CODE_OAUTH_TOKEN`, made with `claude setup-token`.

Without an AI Contour still shows the map, the diff, the commits and the tests.

## Data folder and port

The data folder holds the reviews and their threads, `~/.contour` unless you choose another. The port is 4177, or the next free one. From the command line the same are `--data` and `--port`, or `CONTOUR_DATA` and `CONTOUR_PORT`.

## Projects folder

The folder that holds your checkouts, `~/Projects` unless you choose another. Contour serves the git repositories it finds there. The command line looks a project up in the same folder, or in the one `CONTOUR_PROJECTS` names.

## Analyses at the same time

Settings, Advanced has Analyses at the same time, from 1 to 8. Contour analyses that many reviews together and queues the rest in the order you started them. Two analyses of one review never run together. From the command line it is `CONTOUR_ANALYSES`.

## Git

Contour runs the git your terminal uses. When that is Apple's `/usr/bin/git` shim, it uses the git behind it. `--git <path>` or `CONTOUR_GIT` names another.

## Command line

Settings, Command line shows whether the [`contour` command](cli.md) is installed and where, and the line to add to your shell profile when it is in `~/.contour/bin`.

## Updates

Settings, Updates shows your version, checks for a newer one and downloads it, with its release notes. Contour checks at start and once a day. It needs no token while the repository is public. A GitHub token saved here, or your `gh` login, is only used first when there is one, and helps when GitHub's limit for your network is used up.

## Environment variables

The command line and the app read the variables in the [command line reference](cli.md#environment). If something here does not work, see [Troubleshooting](troubleshooting.md).
