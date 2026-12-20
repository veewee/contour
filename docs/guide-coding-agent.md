# Building with an unattended agent

This guide is for a setup where an agent builds a change on its own, a ticket or a plan of several steps, while you steer it through Contour. You do not sit next to it in the terminal. You open the review when you have a moment, read what it built so far, leave comments on the lines, and the agent picks them up, answers, fixes and commits. At the end it runs the full analysis, gathers proof and marks the review ready, so you read the finished change once before it goes out.

Contour does not run your agent and does not care which one you use. Everything below goes through the `contour` command, so any agent that can run shell commands and keep a background process going can do it. Claude Code users get the [`contour-review` skill](agent.md) on top, which knows most of this already; the instructions here say when to use it and with which flags.

[Reviewing with an unattended agent](guide-review-agent.md) is the other half: an agent that prepares the reviews of your colleagues' changes.

## The loop

```mermaid
flowchart TD
    start(["Task picked up: ticket, plan, issue"]) --> branch[Agent makes a branch<br/>and builds the first step]
    branch --> first[First commit]
    first --> open["contour review checkout --working-tree origin/base<br/>--id task --draft --proof"]
    open --> watch[["contour comments watch<br/>runs in the background"]]
    open --> step[Agent builds the next step]
    step -->|edits show live while you have the review open| step
    step --> commit[Commit the step]
    commit --> rerun["Same command again,<br/>no model calls"]
    rerun --> more{More steps?}
    more -->|yes| step
    more -->|no| final["Final analysis:<br/>--story --history-check --propose --explain --coverage auto"]
    final --> proof[Agent gathers proof per entry point]
    proof --> ready["contour ready"]
    ready --> mr([Push, open the pull or merge request])
    watch -.->|your comment| fix[Agent answers, or fixes, commits<br/>and runs the review again]
    fix -.-> watch
```

There are two loops. The main one walks the steps of the task: build, commit, bring the review up to date. The second one runs next to it for as long as the task lasts: `contour comments watch` prints every comment you write as a JSON line, and the agent acts on it between steps. Because the review follows the agent from the first commit, your comments reach it while it is still working, not after it thinks it is done.

## Uncommitted work or one review per commit

You can follow the agent in two ways. Both keep one review id for the whole task, so threads and read marks carry over.

| | Review of the working tree | Review per commit |
|---|---|---|
| Command | `contour review <checkout> --working-tree origin/<base> --id <id>` | `contour review <checkout> <head sha> origin/<base> --id <id> --branch <branch>` |
| What you see | every commit as a commit, plus what the agent is editing right now, staged and not staged | the commits only |
| Between commits | the diff follows the folder live while the review is open in the viewer | nothing until the next commit |
| Fits | an agent working in its own checkout or worktree | a build that runs somewhere you cannot see the folder, such as a CI job |

I would pick the working tree review whenever the agent works on your machine. You see a step take shape and can stop it early, and the commits still show as commits. Two things to know:

- Contour analyses a working tree review by itself only while you have it open. So the agent runs the same command again after every commit: that brings the review up to the commit whether you are looking or not.
- Never review a commit under the same id (`contour review <checkout> <sha> ... --id <id>`). That turns it into a review of that commit, which stops following the folder.

A working tree review writes no story and runs no History check unless asked, so the intermediate runs cost nothing beyond the analysis on your machine. A review per commit does both on a new review by default, so pass `--no-story --no-history-check` on the intermediate commits there.

## Where to hook in

Most teams already have a flow that takes a ticket to a pull request: read the ticket, make a branch, build the steps, verify, push, open the request. Contour hooks in at five points and changes nothing else.

```mermaid
sequenceDiagram
    autonumber
    participant A as Agent
    participant C as Contour
    participant Y as You
    A->>A: read ticket, make branch, build step 1
    A->>C: commit, then contour review --working-tree --draft --proof
    C-->>Y: Draft review, live while you have it open
    loop every later step
        A->>C: commit, then contour review --working-tree (same id)
        Y->>C: comment on a line
        C-->>A: comments watch prints it
        A->>C: answer in the thread, or fix, commit, resolve, analyse again
    end
    A->>C: last commit, then the final analysis with the AI steps
    A->>C: contour proof add, per entry point
    A->>C: contour ready
    C-->>Y: Ready to read
    Y->>C: last comments, or a go
    A->>A: push, open the pull or merge request
```

| Moment in your flow | What the agent runs |
|---|---|
| After the first commit of the task | `contour review <checkout> --working-tree origin/<base> --id <id> --draft --proof --wait`, then starts `contour comments watch <checkout> <id> --exclude-author "<agent name>"` in the background |
| After every later step commit | `contour review <checkout> --working-tree origin/<base> --id <id> --wait` |
| After the last step, before the request is opened | the same with `--story --history-check --propose --explain --coverage auto`, then `contour proof add` per row of `contour proof list`, then `contour ready <checkout> <id> --author "<agent name>"` |
| After a fix commit asked for in a thread | the run of a step commit; after the final analysis add `--history-check --coverage auto`, so the notes stay in the review |
| When the request is merged | stop the watch |

`--draft` and `--proof` go on the first run only: the review stays a draft until it is marked ready, and keeps asking for proof until you switch it off. Fetch before the first run and pass the remote base, `origin/<base>`. A stale local base pulls unrelated commits into the review.

## What costs tokens

Four steps call a model: the story, the explanation, the History check and the proposed comments. Everything else (the map, the diff, the commits, tests, coverage, proof, threads) is Contour reading your repository. Run the model steps once, on the finished change.

| Step | Flag | When |
|---|---|---|
| Story | `--story` (working tree) or by default (per commit) | final analysis |
| Explanation | `--explain` | final analysis; it is kept on later fix runs |
| History check | `--history-check` | final analysis and every fix after it |
| Proposed comments | `--propose` | final analysis |
| Coverage | `--coverage auto` | final analysis and fixes, from the report your last test run left |

## Instructions for the agent

Put something like this in the instructions your agent reads on every task, such as `CLAUDE.md` or `AGENTS.md`. Change the names, keep what fits.

```markdown
# Contour during a task

I follow your work in Contour and steer it with comments. I am usually not at the terminal.

## Review
- After the first commit of a task, fetch and run
  `contour review <checkout> --working-tree origin/<base> --id <task id> --draft --proof --wait`.
  Use the task's branch slug as the id and keep it for the whole task.
- After every later commit, run the same command without --draft and --proof.
  Never review a commit sha under this id.
- After the last step: the same command with
  `--story --history-check --propose --explain --coverage auto`, then gather proof for every
  row of `contour proof list <checkout> <id>` with `contour proof add`, then
  `contour ready <checkout> <id> --author "<my name>'s agent"`.

## Comments
- Keep `contour comments watch <checkout> <id> --exclude-author "<my name>'s agent"` running in
  the background for the whole task. A comment by author `reviewer` is me.
- Answer every question in its thread, after checking the facts against the code.
- A comment that asks for a change: make it, run the tests, commit, resolve the thread with the
  commit in the closing comment, and run the review again. Several fixes in a row: do them all,
  then run the review once.
- A yes in a Contour thread counts as my yes. Never push, post on the forge or merge without one.
- When you are stuck on a decision that changes what users see, ask it as a comment on the
  review as a whole and carry on with what does not depend on it.
```

## Example prompts

Start a task and let it run:

> Ship ticket SHOP-412 from the plan in docs/plans/shop-412.md. Follow the Contour rules: one working tree review from the first commit, and keep the watch running. I will steer through the review.

Hook Contour into a flow you already have:

> Our ship flow is in .agents/ship.md. Add Contour to it without changing the other steps: a working tree review after the first commit, the same command after every step and fix commit, the full analysis with proof on the last step, and ready before the merge request is opened.

Resume after a break:

> Continue SHOP-412. Read the open threads with `contour comments list <checkout> shop-412 --open` first, answer or fix them, then go on with the plan.

Finish:

> The steps are done. Run the final analysis with the AI steps and coverage, gather proof for every entry point, mark it ready, and tell me which rows have no proof and why.

## Good to know

- The review is a draft while the agent builds. `contour ready --check` prints what is left before it is done: open threads, entry points without proof, a review that is still a draft.
- Drop a screenshot in a comment and the agent gets its path on your machine in the watch line, so it can look at it.
- An agent in a git worktree works the same way: `contour review` takes the worktree folder, and the review goes to the project of its main checkout. See [Worktrees](agent.md#worktrees).
- The [command line reference](cli.md) lists every option, and [Instructions for your agent](agent-instructions.md) has a shorter example to start from.
