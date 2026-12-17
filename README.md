# Contour

Contour turns a change in a PHP, JavaScript, TypeScript, Vue, Svelte, Twig, Python, Rust, Go, C#, Java, Dart, Kotlin, Swift, Ruby, C, C++ or Bash project, Makefiles, justfiles, Dockerfiles and compose files included, into a review you read in the browser: a map of the classes and components it touches, the story of what it does, the diff per commit and the tests that cover it.

It runs on your own machine. The analysis only reads your projects and the reviews stay in `~/.contour`, so your code never leaves your laptop. Only the story and the proposed comments, the AI reviewer, send the change to Claude, and they are optional. Without them you still get the map, the diff, the commits and the tests.

Solo, the app on this page, is free. It needs no account and no sign up.

## Download

Download the app for your system from the [latest release](https://github.com/veewee/contour/releases/latest):

- macOS on Apple Silicon or Intel, as a DMG.
- Windows 10 or 11 on x64, as an installer.
- Linux on x64 or arm64, as a deb or a tar.gz.

The [install guide](docs/install.md) has the steps for each system and what to expect the first time you open it.

## Get started

1. Install the app and open it. The [first start guide](docs/first-start.md) walks through the welcome screen: your projects folder, the AI you want to use, and the `contour` command.
2. Install the review skill for your agent with `contour skills install`.
3. Ask your agent to review a pull or merge request in Contour, for example by pasting its link. The skill starts the analysis and answers your comments in Contour. It can fix what you ask for in a thread, and it only pushes after you say yes.

## Documentation

- [Install](docs/install.md): macOS, Windows and Linux, updates, and moving from Docker.
- [First start](docs/first-start.md): the welcome screen, the AI choice and the `contour` command.

`contour help` lists every command with its options, and `contour help <command>` shows one in detail.

## Feedback

Questions, ideas and bugs go in the [issues](https://github.com/veewee/contour/issues). Do not paste your code or anything from a customer into an issue: describe what you see instead.

## Contour Team

Contour Team is a server your company hosts for its pull and merge requests, with threads shared between reviewers. It is not available yet.

Copyright Toon Verwerft.
