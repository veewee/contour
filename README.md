# Contour

Contour turns a change in a PHP, JavaScript, TypeScript, Vue, Svelte, Twig, Python, Rust, Go, C#, Java, Dart, Kotlin, Swift, Ruby, C, C++ or Bash project, Makefiles, justfiles, Dockerfiles and compose files included, into a review you read in the browser: a map of the classes and components it touches, the story of what it does, the diff per commit and the tests that cover it.

It runs on your own machine. The analysis only reads your projects and the reviews stay in `~/.contour`, so your code never leaves your laptop. Only the steps that use an AI (the story, the proposed comments, the History check and Conclude) send the change to the AI you chose, and they are optional. Without them you still get the map, the diff, the commits and the tests.

Solo, the app you download here, is free for personal and noncommercial use, for a self-employed developer working alone on paid work, and, until Contour Team is available, for companies too. It needs no account. See [Licence](#licence).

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

- [Install](docs/install.md): macOS, Windows and Linux, and updates.
- [First start](docs/first-start.md): the welcome screen, the AI choice and the `contour` command.
- [Reviewing a change](docs/reviewing.md): starting a review, the views of a review, history, coverage and mutants.
- [Tabs and shortcuts](docs/tabs.md): the tabs of the app, find and the keys.
- [Working with your agent](docs/agent.md): the review skill, comments, watch mode, proof and concluding.
- [Instructions for your agent](docs/agent-instructions.md): an example for your `CLAUDE.md`, for any loop where an agent builds in steps.
- [Building with an unattended agent](docs/guide-coding-agent.md): an agent builds a ticket step by step while you steer it through the review, and how to hook Contour into a flow you already have.
- [Reviewing with an unattended agent](docs/guide-review-agent.md): an agent picks up the changes waiting on your review, prepares them in Contour and posts only after your yes.
- [Settings](docs/settings.md): the AI, the data folder, the port and the analyses at the same time.
- [Project configuration](docs/project-configuration.md): `contour.json`, `REVIEW.md` and the rules Contour reads in a project.
- [Languages](docs/languages.md): what Contour reads for JavaScript and TypeScript, tests and type references.
- [Command line](docs/cli.md): every `contour` command with its options.
- [Troubleshooting](docs/troubleshooting.md): what goes wrong and what to do.
- [Feedback](docs/feedback.md): how to report a bug, an idea or a question.
- [Privacy](docs/privacy.md): what the app, this site and GitHub see of you.

## Feedback

Questions, ideas and bugs go in the [issues](https://github.com/veewee/contour/issues). Do not paste your code or anything from a customer into an issue: describe what you see instead.

## Contour Team

Contour Team is a server your company hosts for its pull and merge requests, with threads shared between reviewers. It is not available yet.

## Licence

Solo is free for personal and other noncommercial use under the [PolyForm Strict License 1.0.0](LICENSE.md), which also means you may not redistribute it or make changes to it. A self-employed individual working alone, without employees or team members, may also use it for paid work, for their own clients or on their own products: the licence file has that as an additional permission. Until Contour Team is available, a company may use it for its own work too; that permission ends 60 days after Team is announced in this repository. After that, using it for your work at a company is commercial use, which the licence does not cover; Contour Team is for that.

The licences of the software inside Contour are in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt), which the app carries too.

Copyright Toon Verwerft.
