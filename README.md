# orc.dev

The root of a two-project, ticket-driven development setup, and the checkout that holds all of it:
two programs, and the record of how each was built.

    orc.man/              the chat server: conversations over an OpenAI-compatible model, PWA shell,
                          push notifications, timers and reminders kept on the server
    orc.ai/               the runner: watches a project's mailbox and runs pi agents in Docker against
                          each ticket — coder, reviewer, commit — under a judge's decision
    tickets/orc.man/      orc.man's mailbox: blocked, active, complete
    tickets/orc.ai/       orc.ai's mailbox, worked on by its own pipeline

## The two ways to check this out

Code only, no ticket history:

    git clone --recursive git@github.com:CalebFrench/orc.dev.git
    # or, from an existing root:
    git submodule update --init orc.man orc.ai

Everything, tickets and all:

    git clone --recursive git@github.com:CalebFrench/orc.dev.git
    git -C tickets/orc.man log --oneline | head    # the decisions, not just the code

The mailboxes are separate repositories on purpose. Each project's `config.yaml` points at them
through `../tickets/<name>/`, which is measured against the project's own directory — so the paths
hold wherever the root lands, and the same checkout works at `~/src/orc.dev` and `/srv/orc.dev`.

## Why the split is what it is

Tickets were once plain directories inside each code repository, and they were never tracked by git:
every verdict, refusal and judge decision existed in exactly one copy, on one disk, with no history
and no way to move them. So the queues became repositories — not to keep clones small, but so the
record outlives the machine that wrote it.

Run logs stay out of git entirely. They are agent transcripts and they are large; `.gitignore` keeps
them where they belong.

## One writer

`orc.ai serve` must run against exactly one checkout. Two servers watching the same mailbox is not a
conflict to resolve later — two agents claim the same ticket, and the two worktrees of decisions
merge badly. Whichever machine is authoritative holds the running server; the others are for reading
and pushing.

## Not here

Machine configuration (`~/.config/orc.ai/config.yaml`: the router, the judge, the cap on containers,
the mounts every container gets, and the three stages) and this host's deployment of orc.man. Those
name paths and hosts that belong to one machine, so they are not in git — but they are not
undocumented either. `orc.ai/deploy/machine-config.example.yaml` is the file a new host copies to
start, and `orc.man/deploy/container-config.yaml` the shape orc.man's own config takes inside its
image. Neither is read where it sits; both are the thing you copy from.
