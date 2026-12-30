# Command line

The `contour` command starts reviews, reads and answers their comments and prints their facts, on the Contour that runs on your computer. `contour help` prints this overview, `contour help <command>` shows one command in detail, and `contour help --json` prints the same as JSON for agents.

## Commands

- [`serve`](#serve): Serve the viewer on your projects and open it in the browser.
- [`review`](#review): Start a review on the running Contour and print and open its page.
- [`job`](#job): Print where an analysis on the running Contour is, or follow it to its end.
- [`reviews`](#reviews): List the reviews of a project on the running Contour, newest first.
- [`show`](#show): Print a review's facts for agents: the summary or one part, as text or JSON.
- [`comments`](#comments): Read and add the comments of a review on the running Contour, for agents too.
- [`proof`](#proof): List what a review asks proof for, and add or remove proof, on Contour on your own machine.
- [`ready`](#ready): Mark a review ready for review at its head, or a draft again, on Contour on your own machine.
- [`stop`](#stop): Stop the Contour on that port.
- [`skills`](#skills): List, install or print the Claude Code skills that come with Contour.
- [`version`](#version): Print the version of this executable.
- [`help`](#help): This overview, one command in detail, or either as JSON for agents.

## serve

Serve the viewer on your projects and open it in the browser.

```
contour [serve] [projects folder] [--port <n>] [--data <dir>] [--no-browser]
```

Serves the git checkouts under the projects folder (default ~/Projects) on http://localhost:<port>, keeps the reviews in the data folder and opens the browser. It runs until ctrl-c or contour stop. The first start unpacks the viewer, the grammars and contour-calls into the cache folder. Needs git on PATH; the claude CLI on PATH, logged in or with the ANTHROPIC_ variables, writes the story. It runs the git PATH finds first, or on macOS, when that is Apple's /usr/bin/git shim, the git xcrun finds behind it; --git or CONTOUR_GIT names another, and the start says which. It analyses two reviews at the same time and queues the rest; CONTOUR_ANALYSES sets that from 1 to 8, and two analyses of one review never run together.

Arguments:

- `<projects folder>`, optional: the folder whose git checkouts Contour serves (default ~/Projects)

Options:

- `--port <n>`: the port Contour serves on, or runs on already (default 4177)
- `--data <dir>`: the folder the reviews live in (default ~/.contour)
- `--no-browser`: do not open the browser
- `--git <path>`: the git to run, instead of the one found on PATH (also CONTOUR_GIT)

Exit codes:

- 0: stopped with ctrl-c or contour stop
- 1: git is missing, Contour runs already, no such folder, or the port is taken
- 2: bad usage: an unknown command or option, or missing arguments

Examples:

```
contour
contour ~/code --port 4178
contour serve --data /tmp/contour-reviews --no-browser
```

## review

Start a review on the running Contour and print and open its page.

```
contour review <project folder or id> <head> <base> [--id <id>] [--propose] [--wait], or <project folder or id> --working-tree [<base>]
```

Asks the running Contour to analyse head against base in a project, prints the page that follows the analysis and opens it, in the app or in the browser. When a review with that id exists already, the app shows the review in the tab it has for it, or opens one when it has none, and that page tells the reader once the new analysis is done; a browser opens no new tab then, and --open opens the analysis there anyway. A folder must lie under the projects folder Contour serves and becomes its id there (local/<path>); anything else is taken as the id itself. Contour computes the merge base of head and base itself. When a review with that id is being analysed already, it prints the page of that analysis. With --wait it then follows the analysis to its end, printing a line for each step and one with the merge base it analyses from, and prints the review's page when it is done, or why it failed or was stopped; the browser is opened once, at the start. With --propose as well it then waits for the comments Contour proposes, which may take minutes longer, and ends with what came of them; when that failed it says so on stderr and still exits 0, since the review is there to read. Contour proposes comments at major or above; --propose-min sets that threshold, and what it leaves out under it is counted and can be read in the viewer. With --propose-deep it reviews from the architecture, the line level and the security angle at once, plus contracts, root cause, tests, docs and config, and data where the change touches them, and a second pass with fresh eyes keeps only what it can confirm, at four to nine model calls. With --no-story the analysis writes no story and makes no model call for it; a review that had a story keeps showing it, read only, for the flows that still match the code, and the viewer offers to write it again. The History check, where a model notes what the change undoes of an earlier commit or decision record, runs on a new review and not on one analysed again; --history-check and --no-history-check say otherwise, and it needs a model like the story.

Arguments:

- `<project folder or id>`, required: a checkout under the projects folder, or its id, local/<path>
- `<head>`, required: the commit, branch or ref with the change; left out with --working-tree
- `<base>`, required: the branch or ref it goes into

Options:

- `--id <id>`: the review's name, a-z 0-9 . _ - (default from head); the same id replaces it
- `--branch <branch>`: the branch a head given as a commit was taken from; analysing the review again from the viewer then follows that branch
- `--propose`: also have Contour propose review comments, which sends the change to the model
- `--propose-min <severity>`: the lowest severity Contour proposes, critical, major (default) or minor; implies --propose
- `--propose-deep`: Contour reviews from each angle that applies at once and a second pass checks what it found; four to nine model calls; implies --propose
- `--no-story`: skip the story for this analysis; a review that had one keeps it, read only
- `--story`: write the story, which a review of uncommitted work (--working-tree) leaves out unless asked
- `--history-check`: ask a model for notes on what the change undoes of earlier commits (default for a new review)
- `--no-history-check`: no History check (default when the review exists already)
- `--proof`: ask for proof per entry point the change touches, as the Needs proof box in the viewer does; see contour proof
- `--draft`: follow the review as a draft until its author marks it ready; see contour ready
- `--working-tree`: review the uncommitted changes of the folder, new files included and ignored ones left out, instead of a head; the base is then the only argument, HEAD by default. Contour keeps the staged and the not staged changes as two layers on refs of its own under refs/contour/working-tree/<id>, without touching the checkout or its index, and analyses again by itself while the review is open in the viewer; on a clean folder the review waits for the first change
- `--explain`: have a model explain the change on top of the story, with diagrams Contour draws; it reads the story's facts, not the diff
- `--coverage <report|auto>`: mark which changed lines ran in the tests, from a report your test run wrote: lcov, Cobertura, JaCoCo or Clover (PHPUnit writes Clover), or a mutation report from Stryker or Infection, which also marks lines where a mutant survived; repeat it for several, such as a coverage and a mutation report; the reports are taken as the ones of the head commit. With auto, Contour looks for the reports a test run left in the checkout, from the test tools' config and the usual places, and takes the ones not older than the newest changed file
- `--wait`: wait until the analysis is done, also one that runs already for that id
- `--open`: open the page in the browser also when the review exists already
- `--port <n>`: the port Contour serves on, or runs on already (default 4177)
- `--data <dir>`: the folder the reviews live in (default ~/.contour)
- `--no-browser`: do not open the browser

Exit codes:

- 0: the analysis started, or runs already for that id; with --wait, it is done
- 1: Contour is not running or refused it, or with --wait the analysis failed or was stopped
- 2: bad usage: an unknown command or option, or missing arguments

Examples:

```
contour review ~/Projects/acme/shop feature/checkout main
contour review ~/Projects/acme/shop --working-tree
contour review local/acme/shop 3f2a9c1e origin/main --id pr-12-3f2a9c1e --propose
contour review local/acme/shop 3f2a9c1e origin/main --id pr-12-3f2a9c1e --wait
```

## job

Print where an analysis on the running Contour is, or follow it to its end.

```
contour job <job id> [--wait]
```

Asks the running Contour for an analysis by its job id, the value after ?job= in the page contour review printed, and prints where it is now: the step it is on, the review's page when it is done, or why it failed or was stopped. With --wait it follows the analysis to its end and prints what contour review --wait prints after its first line, and then waits for the proposed comments when the analysis was started with --propose. It opens no browser. When contour review --wait was stopped before the analysis ended, contour job --wait waits for that analysis without starting it again. Contour keeps its jobs in memory, so after a restart it no longer knows the job; contour reviews lists the reviews it made.

Arguments:

- `<job id>`, required: the value after ?job= in the page contour review printed

Options:

- `--wait`: follow the analysis until it is done, and the proposed comments when they run
- `--port <n>`: the port Contour serves on, or runs on already (default 4177)
- `--data <dir>`: the folder the reviews live in (default ~/.contour)

Exit codes:

- 0: the analysis waits, runs or is done; with --wait, it is done
- 1: Contour is not running or no longer knows the job, or the analysis failed or was stopped
- 2: bad usage: an unknown command or option, or missing arguments

Examples:

```
contour job k3x9a0b1
contour job k3x9a0b1 --wait
```

## reviews

List the reviews of a project on the running Contour, newest first.

```
contour reviews <project folder or id> [--json]
```

Prints the reviews Contour has of a project, newest first, one line each: the id, the head's ref and short sha, the base's ref, when it was analysed and how many threads are still open, and the state of the proposed comments when they were asked for. --json prints them as a JSON array of {id, head: {ref, sha}, base: {ref, sha}, createdAt, open: {threads, findings}, picaisso: {state, findings, dropped, note}}, where base.sha is the merge base the review was analysed from, findings counts the proposed comments nobody decided on, and picaisso.state is none (not asked for), skipped (no model), running, done or failed. A project folder is found as for contour review.

Arguments:

- `<project folder or id>`, required: a checkout under the projects folder, or its id, local/<path>

Options:

- `--json`: print them as a JSON array, for agents
- `--port <n>`: the port Contour serves on, or runs on already (default 4177)
- `--data <dir>`: the folder the reviews live in (default ~/.contour)

Exit codes:

- 0: listed, also when there are none
- 1: not under the projects folder, Contour is not running, or no such project
- 2: bad usage: an unknown command or option, or missing arguments

Examples:

```
contour reviews ~/Projects/acme/shop
contour reviews local/acme/shop --json
```

## show

Print a review's facts for agents: the summary or one part, as text or JSON.

```
contour show <project folder or id> <review> [part] [subject] [options]
```

Prints one part of what Contour knows of a review, asked of the running Contour: compact text for a model and a person, or with --json the JSON of the same facts, for scripts. Without a part it prints the summary, which says what changed and lists the other parts with what each holds in this review. The parts are summary (what changed, how big, and what each part holds), limits (what the analysis did not read, and how Contour reads every change), map (areas, layers, symbols and the links between them), symbol <symbol> (one symbol: its role, members, who uses it, what it uses, its tests and threads), trace <member> (the call steps around one method, or the methods that use one symbol), files (the changed files with status, language, lines and symbols, and the code that moved within and between them), order (the changed files in a reading order, --by risk (the default with a risky file), foundation (the default otherwise), tests or usecase, as the Diff shows it), commits (the commits with their files, lines and the symbols they touch), history [<symbol>] (what git says about the changed members before the change: the commits that wrote the changed lines, the commit that added each removed line, reverts and decision records), story (the flows a model wrote, checked against the code), tests (the test cases of the change, added, modified, removed or unchanged), threads (the comment threads and proposals, as contour comments list prints them), proposed (the comments Contour proposed on the change: its state, note and findings with their decisions). Every JSON object starts with show, the version of its shape (1), part, and review {id, project, repo, formatVersion, head, base, createdAt}, where base.sha is the merge base; then summary adds {change, noun, languages, packs, map, story, tests, threads, picaisso, limits, parts}, limits adds {notes, howRead}, map adds {noun, area, hasLanes, empty, areas, classes, links, neighbours}, symbol adds {symbol, reach, members, usedBy, uses, container, tests, threads}, trace adds {ofClass, start, uses, usedBy, testedBy}, files adds {files, moves}, order adds {by, label, offered, missing, groups}, commits adds {excluded, commits}, history adds {source, subject, state, reason, base, months, shallow, members, decisions, otherMembers}, story adds {state, reason, writtenByModel, checks, flows, notInAFlow, rejected, carried}, tests adds {totals, groups}, threads adds {version, threads, proposals}, proposed adds {status, note, findings, below}. A count is a number, and a fact the review does not have is null or [], never a missing key. A text list stops after --limit rows (default 100, 0 for all) and says how many it left out; the JSON is never cut. The map lists every area with its symbols and then the links while both fit the limit, else one block per area; --area <n> lists one area in full, numbered as the viewer heads them, and narrows the JSON to it too. An area name and a story a model wrote are marked (written by a model). A review analysed without a story shows the one it carried from an earlier analysis, as the viewer does: story prints its flows that still match the code after a line that says what it was written for, and the flows it left out with why, and its JSON has carried {head, commits, newCommits, total, leftOut}, which is null for a story written for this analysis; the summary says so on its story line and in story.carried {head, newCommits}. --mermaid prints map and trace as Mermaid source without fences, a flowchart in the same mode as the text. A trace is one level, as the viewer opens it: what the method uses with the line that calls it, who uses it and the tests that call it, each step printed as Class::member() and given in the JSON as the subject that traces it in turn; a member is joined to its symbol as its language joins it, OrderController::store in PHP and EventCard.useCard in TypeScript, and a symbol alone traces the methods that use it. order lists the changed files in the order the Diff's Order shows them, numbered in groups with the reason each file is there, so an agent can read a review the way a reviewer would; --by picks the order, and an order the review has no data for says so and names the others. history is read from git at the base and holds facts only, never a model's words: without a subject it gives one line per changed member, with a symbol or a member it lists each commit that last wrote the changed lines, newest first, the commit that added each removed line, a revert by git's own words with the commit it undoes, and the decision records in the repository that name it. threads prints what contour comments list prints; with --open, threads leaves out the resolved threads and proposed the comments the reviewer decided on. A subject is found by its id, the path of a changed file that declares it, its name, its name in any case, or the end of its id after a separator, in that order; a subject that fits several symbols is refused with each of them, and one that fits none with up to five whose name holds it. A review made by an older version of Contour is refused with the command that analyses it again. It only reads; a project folder is found as for contour review.

Arguments:

- `<project folder or id>`, required: a checkout under the projects folder, or its id, local/<path>
- `<review>`, required: the review's id, as contour reviews lists it
- `<part>`, optional: one of the parts the description names (default summary)
- `<subject>`, optional: what the part is about, for a part that takes one

Options:

- `--json`: print the facts as JSON, for scripts
- `--mermaid`: map and trace: print Mermaid source instead of text
- `--area <n>`: map: one area in full, by its number
- `--by <order>`: order: risk (the default with a risky file), foundation (the default otherwise), tests or usecase (with a story)
- `--limit <n>`: rows per text list (default 100), 0 for all
- `--open`: threads and proposed: only what is open or undecided
- `--port <n>`: the port Contour serves on, or runs on already (default 4177)
- `--data <dir>`: the folder the reviews live in (default ~/.contour)

Exit codes:

- 0: printed
- 1: Contour is not running, or no such review, an older format, or a subject it cannot place
- 2: bad usage: an unknown command or option, or missing arguments

Examples:

```
contour show ~/Projects/acme/shop mr-42
contour show local/acme/shop mr-42 limits --json
contour show local/acme/shop mr-42 map
contour show local/acme/shop mr-42 map --area 2 --limit 0
contour show local/acme/shop mr-42 map --area 2 --mermaid
contour show local/acme/shop mr-42 symbol OrderController
contour show local/acme/shop mr-42 trace OrderController::store --json
contour show local/acme/shop mr-42 order --by tests
contour show local/acme/shop mr-42 history OrderController
contour show local/acme/shop mr-42 proposed --open
```

## comments

Read and add the comments of a review on the running Contour, for agents too.

```
contour comments <action> <project folder or id> <review> [thread id] [comment id | working|waiting|clear] [options]
```

list prints the threads of a review with their comments, where each is and whether it is open (--open leaves resolved ones out); a comment with a rule has ruleState, open, approved or declined, the reviewer's choice on it. add starts a thread on lines of a file at the review's head, or at --commit when the lines were read on one of its commits; without --line it goes on the file's symbol, without --file on the review as a whole. With --propose it is not posted but proposed, as Contour proposes its comments: the reviewer approves it in the viewer, which makes it a thread with the proposal id, or declines it, and list gives each proposal with its state, proposed, approved or declined. reply answers a thread and is always posted, resolve resolves one or opens it again, and with --body adds a closing comment and resolves in one save. edit changes the text of a comment by the same --author and marks it edited; delete removes one by the same --author and moves its replies up to its parent, and deleting the first comment deletes the thread, which is refused while others wrote in it. A comment by the reviewer or imported from a forge is never edited or deleted. A thread or comment id may be shortened to its first 8 characters, as list prints them. watch asks every 2 seconds and prints one JSON line per comment that is new or edited since it started, {key, event, thread, comment, on, file, line, endLine, author, at, body, replyTo, isReply, startedBy, threadOpen, external, and images when the reviewer dropped images in the comment: their paths on this machine, or on a Team server links the token opens, to read}, where event is comment or edited and startedBy is the author of the first comment of the thread; --exclude-author leaves one author out, such as the agent itself. While it runs, the viewer shows the agent as following the review, named by --exclude-author, else as an author would be, and marks each comment the watch handed it as seen by it; a review an agent followed before says when none follows it now. A decision on a proposal is a line too, with event approved or declined, the proposal and proposedBy. So is the reviewer's yes or no on a rule a reply spelled out with --rule: event rule-yes or rule-no, the comment that carries it, and the rule. It runs until stopped, and ends with exit 1 when Contour or the review is gone for about a minute. status tells the reviewer what the agent does with a thread: working on it, or waiting its turn, behind the thread --behind names. The viewer shows it in the thread until the same author writes in it again or the thread is resolved, so a reply ends it without a clear; while the agent's watch is gone it shows that the agent stopped following the review instead, and clear takes it off. It saves no threads. import reads a JSON array on stdin, each {file, line, endLine, commit, body, author, createdAt, external: {source, id, url}, replyTo}, with source github, gitlab or bitbucket and replyTo the external id of the comment it answers; a comment whose external id the review has already is skipped, and one whose line cannot be found at head goes on its file. The author is --author, else git's user.name, else agent; the body is --body or stdin. A comment made in the viewer is listed with the author reviewer. Contour anchors every comment as the Diff does and saves it next to the review, so an open viewer keeps its own changes. It prints what was added, skipped and placed on the file; --json prints the answer as JSON. Nothing is sent to a forge.

Arguments:

- `<action>`, required: list, add, reply, resolve, edit, delete, import, watch or status
- `<project folder or id>`, required: a checkout under the projects folder, or its id, local/<path>
- `<review>`, required: the review's id, as contour review --id named it
- `<thread id>`, optional: the thread, or its first 8 characters
- `<comment id>`, optional: edit, delete: the comment, or its first 8 characters

Options:

- `--file <path>`: add: the file, as the review names it
- `--line <n>`: add: the first line, at head or at --commit
- `--end <n>`: add: the last line (default --line)
- `--commit <sha>`: add: the commit the line numbers belong to (default the head)
- `--to <comment id>`: reply: the comment in the thread it answers, or its first 8 characters
- `--rule <file>`: reply: a JSON file { scores, rule } with the agent's scores of the comment it answers, such as { "structural": 0.85 }, and the rule it spells out, { text, bad, good, home }, with home lint, layer, test or other
- `--author <name>`: who writes it (default git user.name, else agent)
- `--body <text>`: the comment in Markdown; add, reply and edit read stdin without it
- `--open`: list: only the threads that are not resolved
- `--propose`: add: propose the thread for the reviewer to approve or decline
- `--reopen`: resolve: open the thread again
- `--exclude-author <name>`: watch: leave out the comments of this author
- `--behind <thread id>`: status waiting: the thread this one waits behind
- `--json`: print the answer as JSON
- `--port <n>`: the port Contour serves on, or runs on already (default 4177)
- `--data <dir>`: the folder the reviews live in (default ~/.contour)

Exit codes:

- 0: listed, added, skipped as already there, resolved, edited, deleted or the status set
- 1: Contour is not running or stopped answering watch, no such review or thread, or a refusal
- 2: bad usage: an unknown command or option, or missing arguments

Examples:

```
contour comments list ~/Projects/acme/shop mr-42 --open
contour comments add local/acme/shop mr-42 --file src/Refund.php --line 40 --end 44 --body "Why?"
contour comments reply local/acme/shop mr-42 3f2a9c1e --body "Fixed in the next push"
contour comments resolve local/acme/shop mr-42 3f2a9c1e --body "Fixed in 4e1b2c3"
contour comments edit local/acme/shop mr-42 3f2a9c1e c8d1e2f3 --body "Corrected"
contour comments delete local/acme/shop mr-42 3f2a9c1e c8d1e2f3
contour comments watch local/acme/shop mr-42 --exclude-author "Eve's agent"
contour comments import local/acme/shop mr-42 < forge-comments.json
contour comments status local/acme/shop mr-42 3f2a9c1e working --author "Eve's agent"
contour comments status local/acme/shop mr-42 7b1d0e44 waiting --behind 3f2a9c1e --author "Eve's agent"
```

## proof

List what a review asks proof for, and add or remove proof, on Contour on your own machine.

```
contour proof <list|add|remove> <project folder or id> <review> [row id | proof id] [options]
```

A review with proof asked for, by the Needs proof box in the viewer or contour review --proof, has one row per entry point the change touches: a route, a page, a command or a message handler, each named by its symbol id, or symbol::member for a method with its own route, with the kind of proof that fits it. list prints each row with what fits and the proof it has, and the row change for the change as a whole; an item added before newer commits says how many came since, or that history was rewritten; --json prints rows, items with their head and after, and whether proof is asked for. add puts proof on one row: --file a screenshot (png, jpg, gif or webp) or a PDF or an output file (txt, log or json), at most 10 MB, or a video (mp4, webm or mov), at most 50 MB, or text from --body or stdin, such as a request with its response or a command's stdout and stderr; --command and --exit-code keep the command that ran and how it exited apart from that output, so the viewer shows the command above it and marks a non-zero exit; text with a Markdown code block (```json) shows as Markdown, other text as it is; --title names it; --replace makes it the row's only proof, removing what earlier rounds added there. remove deletes one proof item by the id list prints in brackets, with its file. The author is --author, else git's user.name, else agent. Proof is kept next to the review and never sent anywhere. On a Team server only a review a connected agent published with contour publish has proof: that agent adds and removes it, under its own name, and people read it.

Arguments:

- `<action>`, required: list, add or remove
- `<project folder or id>`, required: a checkout under the projects folder, or its id, local/<path>
- `<review>`, required: the review's id, as contour review --id named it
- `<row id>`, optional: add: the row the proof is for, as list prints it, or change
- `<proof id>`, optional: remove: the proof item, as list prints it in brackets

Options:

- `--file <path>`: add: a screenshot, a video or an output file
- `--body <text>`: add: the proof as text; stdin without it or --file
- `--title <text>`: add: a short name for it
- `--author <name>`: add: who adds it (default git user.name, else agent)
- `--command <command>`: add: the command that ran; its output is the body
- `--exit-code <0-255>`: add: how that command exited
- `--replace`: add: remove the proof the row has, so this takes its place
- `--json`: print JSON instead of text
- `--port <n>`: the port Contour serves on, or runs on already (default 4177)
- `--data <dir>`: the folder the reviews live in (default ~/.contour)

Exit codes:

- 0: listed, added or removed
- 1: Contour is not running, or refused it: no such review or row, a file it does not take, or a Team review that keeps no proof
- 2: bad usage: an unknown command or option, or missing arguments

Examples:

```
contour proof list local/acme/shop feature-x
contour proof add local/acme/shop feature-x "App\Controller\Orders::create" --title "Create an order" < request.txt
contour proof add local/acme/shop feature-x change --file checkout.png --replace
contour proof add local/acme/shop feature-x change --command "npm test" --exit-code 1 < npm-test.log
contour proof remove local/acme/shop feature-x 3f9a1c2e
```

## ready

Mark a review ready for review at its head, or a draft again, on Contour on your own machine.

```
contour ready <project folder or id> <review> [--draft | --status | --check] [--author <name>] [--json]
```

A review followed commit by commit, started with contour review --draft, is a draft until its author marks it ready: the viewer shows Draft, then Ready, with the commits that came after it, and counts a draft as left before the review is done. ready marks the review ready at the head of its last analysis, so mark it after the analysis of the commit that finishes the work; a review that was not in draft mode gets draft mode with it. --draft makes it a draft again, --status only prints where it stands. --check prints what is left before the review is done, as the viewer counts it: open threads, entry points without proof when proof is asked for, and a draft; proposed comments, reading and CI are not counted. It exits 3 while anything is left, so a script can wait on it. The author is --author, else git's user.name, else agent. A review without draft mode shows no mark at all. On a Team server only a review a connected agent published with contour publish has a mark, set by that agent under its own name; a review Team made itself follows the request's own draft state.

Arguments:

- `<project folder or id>`, required: a checkout under the projects folder, or its id, local/<path>
- `<review>`, required: the review's id, as contour review --id named it

Options:

- `--draft`: make it a draft again
- `--status`: only print where it stands
- `--check`: print what is left before the review is done, and exit 3 while anything is
- `--author <name>`: who marks it ready (default git user.name, else agent)
- `--json`: print JSON instead of text
- `--port <n>`: the port Contour serves on, or runs on already (default 4177)
- `--data <dir>`: the folder the reviews live in (default ~/.contour)

Exit codes:

- 0: marked, or printed where it stands; with --check, nothing is left
- 1: Contour is not running, or refused it: no such review, or a Team review that has no mark
- 2: bad usage: an unknown command or option, or missing arguments
- 3: with --check, something is left before the review is done

Examples:

```
contour review local/acme/shop feature-x main --id feature-x --draft --wait
contour ready local/acme/shop feature-x --author "Eve's agent"
contour ready local/acme/shop feature-x --status
contour ready local/acme/shop feature-x --check
```

## stop

Stop the Contour on that port.

```
contour stop [--port <n>] [--data <dir>]
```

Stops the Contour this executable started on that port, after the analyses it runs have stopped. It finds it by the state file in the data folder, so --data has to match the one it was started with. When that folder has no record and something answers on the port, it says so and leaves it running.

Options:

- `--port <n>`: the port Contour serves on, or runs on already (default 4177)
- `--data <dir>`: the folder the reviews live in (default ~/.contour)

Exit codes:

- 0: stopped, or it was not running
- 1: it did not stop within 10 seconds, or something this data folder has no record of answers on the port
- 2: bad usage: an unknown command or option, or missing arguments

Examples:

```
contour stop
contour stop --port 4178
```

## skills

List, install or print the Claude Code skills that come with Contour.

```
contour skills [install [name...] [--force] | show <name>]
```

Without more it lists the skills, with a line about each. install writes them to ~/.claude/skills/<name>/, all of them when no name is given, each skill with its whole folder and a file .contour-installed that records what it wrote, and says what it installed and where. A copy that differs is replaced only when it is still as Contour wrote it, or with --force; otherwise it names the file you edited and leaves the skill alone. show prints a skill's SKILL.md, for > file or a pipe. A new executable brings the skills Contour installed before up to date when it starts, leaving one you edited alone.

Arguments:

- `<install or show>`, optional: what to do; without it the skills are listed
- `<name>`, optional: the skill; install takes several, or none for all

Options:

- `--force`: with install, overwrite a skill even when you edited it

Exit codes:

- 0: listed, installed or printed
- 1: no such skill, or a skill you edited was left alone
- 2: bad usage: an unknown command or option, or missing arguments

Examples:

```
contour skills
contour skills install
contour skills install contour-review --force
contour skills show contour-review > SKILL.md
```

## version

Print the version of this executable.

```
contour --version
```

Prints contour and the version, which is the version of the server and the commit it was built from. contour version and contour -v do the same.

Exit codes:

- 0: printed

Examples:

```
contour --version
```

## help

This overview, one command in detail, or either as JSON for agents.

```
contour help [command] [--json]
```

Without a command it prints the overview, with one it prints that command in detail; contour <command> --help does the same. --json prints the same content as a JSON document: name, version, summary, commands (name, usage, summary, description, args, options, examples, exitCodes, env), env and files, or the one command.

Arguments:

- `<command>`, optional: the command to show in detail

Options:

- `--json`: print it as JSON, for agents

Exit codes:

- 0: printed
- 2: no such command

Examples:

```
contour help review
contour help --json
contour help review --json
```

## Environment

- `CONTOUR_PORT`: the port to serve on, or to find a running Contour on (default 4177)
- `CONTOUR_DATA`: the folder the reviews live in (default ~/.contour)
- `CONTOUR_NO_BROWSER`: set to 1 to keep the browser closed
- `CONTOUR_URL`: the Contour that review, job, reviews, show and comments talk to (default http://localhost:<port>)
- `CONTOUR_PROJECTS`: where review, reviews, show and comments look up a project folder (default what Contour serves)
- `CONTOUR_CACHE`: where the executable unpacks its files (default ~/Library/Caches/contour)
- `CONTOUR_GIT`: the git to run; --git wins over it (default the git on PATH, past Apple's shim)
- `CLAUDE_CODE_OAUTH_TOKEN`: subscription token for the story and the proposed comments, read by the claude CLI
- `ANTHROPIC_API_KEY`: API key for the claude CLI, instead of a token
- `ANTHROPIC_BASE_URL`: a router or gateway for the claude CLI, with ANTHROPIC_AUTH_TOKEN
- `ANTHROPIC_AUTH_TOKEN`: the token for ANTHROPIC_BASE_URL
- `ANTHROPIC_MODEL`: the model the claude CLI uses

## Files

- `~/.contour`: the reviews and their threads (--data, CONTOUR_DATA)
- `~/.contour/contour-<port>.json`: the running Contour on that port, for stop and review
- `~/.claude/skills`: where contour skills install writes the skills, one folder each
- `~/Library/Caches/contour`: the unpacked viewer, grammars and contour-calls, per build
