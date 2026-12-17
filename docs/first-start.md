# First start

The first time you open Contour it asks for your admin password once, to put the `contour` command in `/usr/local/bin`. If you decline, it uses `~/.contour/bin` instead, and Settings, Command line shows the line to add to your shell profile.

## The welcome screen

A welcome screen opens with three steps.

1. Your projects: the folder that holds your checkouts, `~/Projects` unless you choose another. It says how many git repositories it finds there.
2. AI for the story and the proposed comments. You can use Claude Code or the Cursor agent on this computer (offered when Contour finds them, and used with your own login), an Anthropic API key, a custom router with its address and token, or no AI for now. Press Test connection to check it. [Settings](settings.md#ai) says more about the AI and its credentials. Keys and tokens are kept in the macOS Keychain.
3. The command line and your agent: whether the `contour` command is installed, and Install the skill, which does what `contour skills install` does.

Get started saves your choices and opens the projects. Skip for now saves nothing. The welcome screen shows once, and everything on it can be changed later in Settings, where the data folder (`~/.contour`) and the port (4177, or the next free one) are too.

## How the AI picks its credentials

The story and the proposed comments run the `claude` CLI. It picks its credentials in this order, and Contour shows which one it found on the start screen:

1. A router or gateway: `ANTHROPIC_BASE_URL` and `ANTHROPIC_AUTH_TOKEN`.
2. An API key: `ANTHROPIC_API_KEY`.
3. A subscription token: `CLAUDE_CODE_OAUTH_TOKEN`, made with `claude setup-token` (Pro, Max, Team or Enterprise). It is valid for a year.

Without any of these Contour still shows the map, the diff, the commits and the tests. Only the story, the proposed comments and Conclude need the AI.

## The contour command and your agent

Check that the command is there and install the review skill for your agent:

```
contour help
contour skills install
```

Then ask your agent to review a pull or merge request in Contour, for example by pasting its link. [Working with your agent](agent.md) has the details. The skill starts the analysis, answers your comments in Contour and can fix what you ask for in a thread. It commits locally and only pushes after you say yes in a comment.

`contour review` starts the app when it is not running.

## Day to day

Closing the window keeps Contour running in the menu bar, so the command and your agent keep working. Quit from the menu bar icon.

The [command line reference](cli.md) and `contour help` list the commands, their options and the environment variables. `contour help <command>` shows one in detail, and `contour help --json` prints the same as JSON for agents such as Claude Code.

Next: [reviewing a change](reviewing.md).
