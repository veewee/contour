# Working with your agent

Contour comes with a skill, `contour-review`, for Claude Code. [Instructions for your agent](agent-instructions.md) has an example of what to put in your own `CLAUDE.md` so the agent reviews at the moments you want. Install it once with `contour skills install`, which writes it to `~/.claude/skills/contour-review/`. `contour skills` lists the skills and `contour skills show contour-review` prints one. Installing again replaces a copy only while it is as Contour wrote it. When you edited it, the command names the file and leaves it alone, and `--force` overwrites it.

Two guides show whole setups with diagrams and example prompts, for any agent: [Building with an unattended agent](guide-coding-agent.md) and [Reviewing with an unattended agent](guide-review-agent.md).

Then paste a pull or merge request link into Claude Code. The agent finds your checkout, fetches the request, starts the review with `contour review` and gives you the link to the page. It reads the review with [`contour show`](cli.md#show), so it does not need screenshots. What it reads is described in [Reviewing a change](reviewing.md).

## Questions before the review

Before the review starts the agent asks a few things together, and leaves out what you already said:

- Whose change it is. On someone else's change the agent reads, looks things up, answers and proposes, and never changes the code. On your own change, a pre-review before you ask colleagues, it also makes the fixes you ask for in Contour.
- The source document, such as the Jira issue the change was made for, or none.
- Whether to follow the review and answer comments as they come in (watch mode), on by default.
- The name the agent posts under, your first name with "'s agent" unless you name another.
- Whether Contour should review the change as well and propose comments. That spends tokens of your subscription or router, so the agent adds it only on a yes.

## Worktrees

`contour review`, `contour comments`, `contour reviews` and `contour show` take a git worktree as the checkout. A review of a worktree goes to the project of its main checkout, with that checkout's other reviews, also when the worktree sits outside your projects folder. If the main repository no longer knows the folder, because of a prune or a remove, Contour says so: run `git worktree repair` in the main repository, or remove the folder.

## Comments

[`contour comments`](cli.md#comments) reads and adds the comments of a review, so an agent can take part in it. Contour's own proposed comments follow your [`REVIEW.md`](project-configuration.md#reviewmd). The agent answers questions on a line in the thread. With `--propose` it adds a finding as a proposed comment, which you approve or decline in the viewer. Approved comments become threads on the line. The agent never posts on your behalf outside Contour without a yes from you.

A request that already has comments on GitHub, GitLab or Bitbucket gets them imported into the review, read with whatever forge access you have: MCP tools, `gh` or `glab`. Each keeps its link back to the forge, and importing again adds nothing twice.

## Source document check

With a source document, the agent checks the change against it once the review is done. It tells you what matches, what deviates and whether the deviation holds up, and what looks odd, such as something the document does not ask for, leftovers or missing tests, each with `file:line`. It proposes the deviations that do not hold up and the odd things as comments in the review.

## Watch mode

Every commit the agent makes shows up in your open review. Ask a question on a line and the agent answers in the thread. On your own change, ask for a change and the agent makes it, commits it locally, resolves the thread and analyses the review again. It pushes only after you say yes in a comment.

Drop or paste a screenshot into a comment and the agent looks at it.

## Proof for every entry point

For your own change, a review can ask for proof: it lists every route, page, command and message handler the change touches, and says which proof fits, such as a request and its response, a screenshot or video, or a command's output. The agent adds proof with [`contour proof add`](cli.md#proof), and you can add it on the Proof tab. A review is started with proof asked for through the Needs proof box or `contour review --proof`.

Each proof item shows the commit the review was at when it was added, and says when commits have come since. You can comment on a proof item, replace it or remove it.

## Draft until ready

When the agent builds a change while you follow along commit by commit, the first review starts with `--draft`. The review then shows Draft until the agent marks it ready with [`contour ready`](cli.md#ready), so a reviewer can tell work in progress from work to review. `contour ready --check` prints what is left before a review is done: open threads, entry points without proof and a review that is still a draft.

## Concluding

The top bar says what is left: open threads, unread files, entry points without proof and failing CI. Conclude resolves the threads and drafts what goes back to the author, with a line comment for each thing the author has to act on. Change the draft until it reads right. Then your agent posts it on the pull request, after a yes from you, or you copy it.

If something does not work as described here, see [Troubleshooting](troubleshooting.md).
