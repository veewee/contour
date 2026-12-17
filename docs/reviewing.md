# Reviewing a change

## Starting a review

There are three ways to start one.

- In the app, open a project and start a review from its start screen. Branches and commits are as fresh as the last `git fetch` in your checkout. The Fetch button on a project page runs one, with your own SSH agent, `known_hosts` and `~/.ssh/config`.
- From the command line: [`contour review <project folder> <head> <base>`](cli.md#review) starts a review on the running Contour and opens its page, for example `contour review ~/Projects/acme/shop feature/checkout main`. If Contour is not running, the command starts it.
- Through your agent: paste a pull or merge request link into Claude Code and let the `contour-review` skill do the rest. See [Working with your agent](agent.md).

`contour review` takes options for the comments Contour proposes (`--propose`), for the History check (`--history-check` or `--no-history-check`), for a name of your own (`--id`), and for waiting until the analysis is done (`--wait`). The [command line reference](cli.md) lists them all.

Run `composer install` or `npm install` (or the yarn, pnpm or bun equivalent) in the project first if you can. Without `vendor/` or `node_modules/` the review still works, with fewer facts about what the packages add, and the analysis steps page says what was left out.

The analysis reads your repository and never writes to it. Only a fetch writes git's own files, as a fetch on your computer does. Contour analyses two reviews at the same time and queues the rest; Settings, Advanced has Analyses at the same time, from 1 to 8.

## Reading a review

A review has these views, in the tabs at the top.

- Map: the classes and components the change touches, drawn by layer. Click one and everything it touches lights up.
- Story: what the change does, as flows written out step by step, and a trace that shows the code of every step one under the other. Tick Explain when you start an analysis, and the Story opens on "The change in short": what the change is about, its design and where its complexity sits, with diagrams.
- Diff: every line one click from its context. Hover a call to peek at its code, click it to open the method. Cmd or Ctrl+click on a variable or property goes to where it is declared. A changed method shows the tests that call it.
- Order: in the Diff's navigator, next to Files and Trace. It lists the changed files in an order to read them, with the reason under each file. Risk first puts the files where a mistake costs most up front (secrets, access rules, CI, agent instructions, migrations, payments, dependencies) and is the default when the change has one. Foundation first reads the code that is used before the code that uses it, with each test under what it covers. Tests first starts from the tests, and Use case first follows the flows of the story, so it needs a story. Next unread marks the file you are on as read and opens the next one, key `u`, and a click on a group's heading narrows the list to that group. `contour show <review> order` prints the same order for an agent.
- Commits: the change commit by commit, with a Done button for each. When a commit rewrites an earlier one, you read the original and its fix together.
- Tests: the tests that cover the change. Each changed test file lists its tests as new, changed or removed. [Languages](languages.md) says which languages have this.
- Proof and Conversation: proof for each entry point of the change, and the threads on the review.

In a review of more than one language, a click on a language pill in the top bar narrows the review to that language, and a second click shows every language again.

Threads are stored with the review in `~/.contour`. Read marks live in your browser.

A Redoc page committed next to an OpenAPI spec opens from the Diff in a new tab, served from the commit the review was made of, never from your working tree. It runs sandboxed, so it cannot reach Contour, and it loads Redoc's script and fonts from the internet when it was built with `redocly build-docs`.

## History of the changed lines

Every analysis reads what git says about the changed members at the base: the commits that last wrote the changed lines, the commit that added each removed line, reverts by git's own "This reverts commit", how often the member changed in the year before, and the decision records in the repository (folders such as `docs/adr`, `docs/decisions` or `adr`) that name the file or the class.

In the Diff a member with history gets a History chip beside Tests that opens the commits under its bar. `contour show <review> history` prints them.

The History check is the optional part that a model writes. It reads each changed member's diff next to those facts and notes only where the change undoes or contradicts what a cited commit or decision record was there for, such as a removed guard a commit added against double charges. A note that cites a commit outside that member's history, or quotes something no commit says, is dropped. Notes show as an amber chip on the member bar, marked as a model's words, and Dismiss puts one away.

## Coverage and mutants

Pass the report your test run wrote and Contour marks which changed lines ran in your tests: green for ran, amber for ran with a mutant that survived, red for did not run. `contour review ... --coverage auto` finds the reports itself. [Project configuration](project-configuration.md#reports) says which formats and tools it reads. Contour reads the report and never runs your tests.

## Facts for agents and scripts

`contour show <project folder or id> <review> [part] [subject]` prints what Contour knows of a review as compact text, for an agent that would otherwise take screenshots of the map, and for you in a terminal. Without a part it prints the summary: what changed, how big it is, and a line per part. The parts are `limits`, `map`, `symbol <name>`, `trace <Class::method>`, `files`, `order`, `commits`, `history [name]`, `story`, `tests`, `threads` and `picaisso` (the comments Contour proposes).

`--json` prints the same facts as JSON (see [`contour show`](cli.md#show)), and `--mermaid` prints the map or a trace as Mermaid source. A text list stops at 100 rows and says how many it left out; `--limit 0` prints all of them. `contour help show` lists the parts and the keys of their JSON.

Next: [working with your agent](agent.md).
