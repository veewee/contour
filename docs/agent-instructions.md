# Instructions for your agent

The `contour-review` skill knows how to run Contour: where to find the checkout, how to read a review, how to answer a thread. It does not know when you want a review, how much you want to spend on it, or what counts as done in your way of working. That belongs in the instructions your agent already reads, such as `CLAUDE.md` in a project or in your home folder.

Below is an example you can copy and change. It fits any loop where an agent builds something in steps and you follow along: a ticket, a refactor, a migration. Keep the lines that match how you work and delete the rest. [Building with an unattended agent](guide-coding-agent.md) explains the whole loop with diagrams, and [Reviewing with an unattended agent](guide-review-agent.md) does the same for reviews of your colleagues' changes.

## Example

```markdown
# Contour reviews

I follow your work in Contour while you build, and I read the finished change there before it goes out.

## When to review

- When I paste a pull or merge request link, use the contour-review skill.
- When you build something in steps for me, start a review of your working tree after the first commit and run the same command again after every later commit. Keep one review id for the whole task with `--id`, so threads and read marks carry over, and never review a commit sha under that id.
- Fetch first and pass the remote base, `origin/<base>`, never the bare local branch name. A stale local base pulls unrelated commits into the review.

## What a review costs

The story, the proposed comments, the History check and the explanation each call a model, so run them once, on the last commit of a task. A review of the working tree runs none of them unless asked, so before that:

    contour review <checkout> --working-tree origin/<base> --id <id> --wait

Start the first review with `--draft`, so I can see it is still work in progress, and with `--proof` when the change has entry points I want proof for.

On the last commit:

    contour review <checkout> --working-tree origin/<base> --id <id> --story --history-check --propose --explain --coverage auto --wait

Then mark it ready with `contour ready <checkout> <id>`.

## While I read

- Keep watch mode on for as long as the task runs. Answer every comment in its thread, and check the facts in your answer against the code first.
- When a comment asks for a change, make it, run the tests, commit, resolve the thread and analyse again. Make all the fixes that came in together first, then analyse once.
- Never push without a yes in a comment. On someone else's change never edit anything: answer in the thread instead.
- Read the History check notes as soon as the final review is done and answer each one in the chat before you change anything.
- Do not run the tests only to make a coverage report. Use the report the last test run left.
```

## What each part does

The first section decides when a review starts. Reviewing after every commit is what lets you follow the change as it grows, and what makes watch mode useful, since your comments reach the agent while it is still working.

The second section keeps the cost down. A review of an intermediate commit is the map, the diff, the commits and the tests, which need no model. The steps that do call one run on the final commit, when the change is finished and worth reading as a whole. If you would rather have the story on every commit, pass `--story` every time. The [command line reference](cli.md) lists every option of `contour review`.

The third section is how the agent behaves while you read. The skill already follows most of this, and writing it down in your own words makes it hold even when you start from a prompt that never mentions Contour.

Next to this, say where your own rules differ: a name the agent posts under, a source document such as the Jira issue the change is for, or proof you want for every entry point. See [Working with your agent](agent.md) for what the skill asks about.
