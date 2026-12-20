# Reviewing with an unattended agent

This guide is for a setup where an agent prepares the reviews of your colleagues' changes, without you starting each one. It watches for work waiting on you, such as tickets assigned to you in a Code review status or pull requests that ask for your review, checks out the change, starts the review in Contour, checks it against the ticket and tells you it is ready. You read it in Contour and comment on the lines. The agent answers your questions in the threads, drafts what goes back to the author, and posts it on the forge only after your yes.

The agent is a reader here: it never changes the author's code. You stay the reviewer, and Contour is where you steer it.

Contour does not run your agent. Everything below goes through the `contour` command plus whatever your agent already uses to reach your issue tracker and forge (`gh`, `glab`, an MCP server, a Jira CLI). Claude Code users get the [`contour-review` skill](agent.md), which knows the review side; the instructions here add the part that makes it unattended. [Building with an unattended agent](guide-coding-agent.md) is the other half: an agent that builds a change while you steer.

## The setup

```mermaid
flowchart TD
    subgraph sources [Work waiting on you]
        jira[Issue tracker<br/>assigned to you, status Code review]
        forge[Forge<br/>review requested from you]
    end
    poll[[Poller<br/>every few minutes]]
    agent[Review agent<br/>reader, never edits code]
    contour[(Contour<br/>on your machine)]
    you((You))
    jira --> poll
    forge --> poll
    poll -->|new request or new push| agent
    agent -->|checkout, contour review,<br/>source document check| contour
    contour --> you
    you -->|comments, Conclude, a yes| contour
    contour -->|comments watch| agent
    agent -->|after your yes:<br/>post summary, hand back| forge
    agent -->|after your yes:<br/>comment, assign to author| jira
```

There are three parts. A poller looks for work on a schedule and wakes the agent only when something changed. The agent prepares the review and then follows it with `contour comments watch`. You read in Contour, where a comment is the only way you need to talk to it.

## Finding the work

Make the trigger a query, not a list you keep by hand. Two that work well:

- In the issue tracker: tickets assigned to you in your review status. In Jira, `assignee = currentUser() AND status = "Code review"`. Teams that do not set reviewers on the forge often track it here, so widen it to the whole project's Code review column when that is how your team works, and let the agent ask which ones are yours.
- On the forge: open requests that ask for your review. `gh search prs --review-requested=@me --state=open` on GitHub, `glab mr list --reviewer=@me` on GitLab.

Run it on a schedule: a cron job, a loop in your agent (`/loop` in Claude Code), or a scheduled cloud task. Compare the result with what the agent already handled, by request number and head commit, and wake it only for a new request or a new push. That keeps an idle afternoon at zero tokens.

## One review, step by step

```mermaid
sequenceDiagram
    autonumber
    participant P as Poller
    participant A as Review agent
    participant C as Contour
    participant Y as You
    participant F as Forge and tracker
    P->>A: SHOP-388 waits on you, request !214, head 9c1e2f4
    A->>A: fetch, worktree of the head
    A->>C: contour reviews --json, is there a review of !214 already?
    A->>C: contour review worktree 9c1e2f4 origin/main --id mr-214 --branch feature/x
    A->>C: source document check against SHOP-388, proposed comments
    A-->>Y: "mr-214 is ready to read" (chat, or a notification)
    Y->>C: comments on lines
    C-->>A: comments watch
    A->>C: answers in the threads, with facts from the code
    Y->>C: Conclude
    C-->>A: draft thread for the request
    Y->>C: "yes, post it"
    A->>F: line comments and a note on !214
    A->>F: short comment on SHOP-388, assign to the author
    A->>C: reply with links to what was posted
```

What the agent runs, per step:

| Step | Command or action |
|---|---|
| Find an earlier review | `contour reviews <checkout> --json`: a review whose id is `mr-<n>` or `pr-<n>`, or whose `head.ref` is the source branch. Continue it with the same `--id`, so your threads and read marks carry over. |
| Start or update the review | `contour review <checkout or worktree> <head sha> origin/<target> --id mr-<n> --branch <source branch> --wait`, with `--propose` when you want Contour's own comments as proposals |
| Bring in what was said already | the request's forge comments, read with `gh` or `glab`, through `contour comments import` |
| Check against the ticket | read the ticket, compare it with `contour show`, and add what deviates as proposed comments with `contour comments add --propose` |
| Follow the review | `contour comments watch <checkout> mr-<n> --exclude-author "<agent name>"` in the background |
| After your Conclude and yes | post the draft on the forge, comment on the ticket, assign it back to the author, reply in the thread with the links |
| After the merge | stop the watch and remove the worktree |

A new push on a request you are reviewing is a new run with the same id. Contour finds the reviewed commits again by their content, also after a rebase, and shows you what came after your last read.

## Asking for proof

A review started with `--proof` lists every route, page, command and message handler the change touches. On a colleague's change the agent can gather the proof itself, from a worktree of the head: a request and its response, a screenshot of the page, a test run. You then read the change next to evidence that it works, instead of taking the description on trust. Anything that needs credentials, such as a login as a fixture user, should wait for your yes in a comment.

## Instructions for the agent

A role file for the review agent, for `CLAUDE.md`, `AGENTS.md` or the prompt your poller passes:

```markdown
# Review agent

You prepare reviews of my colleagues' changes in Contour. You are a reader: never change,
commit or push their code.

## Work
- Waiting on me: issues assigned to me in status "Code review", and pull or merge requests
  that request my review. A new request or a new push on one is a job.
- Per job: fetch, make a worktree of the head, look for an earlier review with
  `contour reviews <checkout> --json`, then
  `contour review <worktree> <head sha> origin/<target> --id mr-<n> --branch <source> --proof --wait`.
- Read the ticket once and check the change against it. Propose what deviates with
  `contour comments add --propose`, with file:line. Gather proof from the worktree.
- Keep `contour comments watch <checkout> mr-<n> --exclude-author "<my name>'s agent"` running
  until the request is merged. A comment by author `reviewer` is me.
- Answer my questions in the thread, with the facts checked against the code at the head.
  A judgement about code names the head sha it was made at.

## Posting
- A yes in a Contour thread counts as my yes. Without one, post nothing on the forge or in the
  tracker.
- After I conclude and say yes: post the draft as line comments and one note, add one short,
  friendly comment on the ticket that points at the request, and assign the ticket to the author.
- Keep notifications to colleagues low: a clean change gets no summary, and never post the same
  point on the forge and in the ticket.
- After the merge, stop the watch and remove the worktree.
```

## Example prompts

Set up the poller:

> Every 10 minutes, list the Jira issues assigned to me in status Code review and the merge requests that request my review. For each new one, or one with a new push, prepare a Contour review as described in roles/reviewer.md. Tell me in one line per review when it is ready to read.

Prepare one review by hand:

> Prepare the review of https://gitlab.example.com/shop/api/-/merge_requests/214 in Contour, check it against SHOP-388, gather proof and follow my comments.

After reading:

> I concluded mr-214. Post the draft as line comments, put a short comment on SHOP-388 for the author and assign it back to them.

A quick status:

> Which reviews are waiting on me, and which have threads where the author or you answered since I last looked?

## Good to know

- Your comments carry the author `reviewer`, and the agent's carry the name you gave it. That is how the agent tells your yes from its own replies; the name is free text, so let only your own agents post in your reviews.
- The model steps cost tokens. A colleague's change is usually worth the story and the History check, which a new review per commit runs by default. Add `--propose` only when you want Contour's own comments as well, or set it in the role file.
- Conclude in the viewer resolves the open threads and writes the draft for the request as a thread of its own. That thread is the summary the agent posts, so it does not need to write one.
- See [Working with your agent](agent.md) for the questions the skill asks, watch mode and Conclude, and the [command line reference](cli.md) for every option.
