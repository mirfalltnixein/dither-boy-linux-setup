---
name: lific-tickets
description: Track work as tickets in Lific through the lific MCP server, in the Lific project named like this git repo. Use it when starting a task, before handing tasks to subagents, and when a task is finished, so ticket statuses stay current.
---

# Lific tickets

Work in this repo is tracked in Lific through the `lific` MCP tools (`mcp__lific__*`). If those tools aren't available, tell the user once and do the task without tickets.

## Find the project

The project has the same name as the repo. Get the repo name with this command. It gives the main repo's name inside a worktree too, and the current folder's name outside git:

    basename -s .git "$(git remote get-url origin 2>/dev/null || { d=$(git rev-parse --path-format=absolute --git-common-dir 2>/dev/null) && dirname "$d"; } || pwd)"

Call `list_resources(resource_type='project')` and take the project whose name matches, ignoring case. Pass its identifier as `project` in every call.

If no project matches, ask the user before creating one with `manage_resource(resource_type='project', action='create', name=<repo name>, identifier=<short uppercase code>)`. A subagent doesn't create projects: it says so in its report and works without tickets.

## Starting a task

1. Call `get_briefing(project=...)`. Then look for tickets that cover the task: `search(query=<key words>, project=...)`, and `list_issues(project=..., workable=true)` for open work.
2. If a ticket covers the task, read it with `get_issue`; its description and comments are part of the task. Set `status='active'` with `update_issue`.
3. If none does, create one with `create_issue`: a short title, the goal as the description, `status='active'`, and the module that fits (`list_resources(resource_type='module', project=...)`). Questions and lookups that change nothing don't need a ticket.
4. When you pick work yourself (for example "take the next ticket"), take only workable tickets. A ticket marked for a person (`for:human` or `for:@name`) isn't yours.
5. If another agent gave you the task with a ticket ID, read the ticket but don't change its status. The agent that gave you the task closes it after reviewing your work.

## Tickets that need the user

A ticket only the user can do, such as a decision, a playtest or a review, is assigned to them by their Lific username: `assignees=['chris']`, not `['human']`. Ticket work that agents do stays unassigned.

## Handing tasks to subagents

Before you launch a subagent, do the steps under "Starting a task" for its task. Put the ticket ID and the parts of the ticket that matter in the brief, and tell the subagent to leave the status alone. You set it after you've reviewed the work.

## Finishing a task

Update the ticket before you report to the user, so the two agree:

- Done: `update_issue(identifier=..., status='done', evidence=...)`. The evidence says how you checked the work: the tests you ran and their results, and the commit hash.
- Partly done or stopped: keep it `active`, or set it back to `todo` if nobody will continue soon. Then use `add_comment` to say what's done and what's left.
- Dropped by the user: set `status='cancelled'` and add a comment saying why.
