# Handoff — 2026-12-26

Three goals, in order. Anything about what is committed, dirty or merged is `git status` and
`git submodule status` away — one note: **orc.ai is dirty**, with the half-applied mount `base:` change
below, and nothing else.

## Goal 1 — the directory reorg, finished and proven

Done: both code repos pushed with history intact; both mailboxes became repos with one snapshot
commit each (there was no history — `tickets/` was never tracked); each project reads its mailbox at
`../tickets/<name>/`, which resolves against the project directory so `~/src/orc.dev` and
`/srv/orc.dev` need no edits; `server.projects` and `git.worktreeDir` in `~/.config/orc.ai/config.yaml`
point at the new paths; worktrees now land in `/home/cfrench/.orc.ai/worktrees/<ticket-id>`.

Open, in order:

1. **Finish `mount.base`.** A relative mount source means the run's worktree; it needs to be able to
   mean the checkout, because `orc-agent/models.json` and `mcp.json` are written by the server into
   the checkout and are on no branch. Written so far, in `orc.ai/src/config.go`: the
   `mountBaseWorktree` / `mountBaseProject` constants, `Mount.Base`, and `validateMounts` normalising
   an unset base to `worktree` and refusing an unknown word, a base on a tmpfs, and a base beside an
   absolute source. Still to do:
   - `toMounts` (`orc.ai/src/agent.go:1286`) takes the project directory as well as the tree and joins
     a relative source against `cfg.Docker.WorkDir` when `Base == mountBaseProject`, against the tree
     otherwise. Keep the stat where it is — the generated files are written during startup, so checking
     at load would refuse the first server ever run on a fresh checkout. Error text should name which
     of the two it looked in.
   - `mountsFor` (`agent.go:1244`) passes `cfg.Docker.WorkDir`, and its comment about relative sources
     says what both bases mean.
   - Tests: new `orc.ai/src/agent_mountbase_test.go`, built on the `ticketMounts` harness in
     `agent_ticketmount_test.go` (it plants names in `tree` and `repoTree` separately and returns both
     paths, so "which one did the container get" is one assertion). Cover default = worktree, explicit
     `worktree`, `project` resolved to the repo, `project` when the name exists in **both** trees, and
     a missing source under each base saying which tree it looked in. For the three refusals use
     `writeLocal` + `loadConfig("")` as in `config_test.go`.
   - Gate: `cd orc.ai/src && go build ./... && go vet ./... && gofmt -l . && go test ./...`.
   - Then in **both** `config.yaml` files replace the two absolute mount sources with
     `{source: ./orc-agent/models.json, base: project, ...}` and the mcp.json pair, restart the server,
     and run the smoke ticket below.
2. **Smoke run.** No agent has run since the move. Containers mount the repo, and the model catalog
   comes from that mount — only a real run proves it. One throwaway ticket, coder only, cancel once the
   worktree exists and answers.
3. **Delete the symlinks** `~/src/orc.man` and `~/src/orc.ai` after 1 lands. Until then the old
   absolute mount paths still resolve, which is exactly why the bug is invisible.

## Goal 2 — deploy fwd1 from the new layout

fwd1 runs the deployed build at `0.0.0.0:8097`, behind `https://ai.external.calebmfrench.com`, data in
`/srv/orc.man/data`, config `/srv/orc.man/config.yaml` (0600). To see how far behind it is, diff the
commit it was built from against `main` in orc.man — the build has no version stamp in it yet, which is
worth a ticket of its own.

What's missing is one read credential: fwd1 has no way to clone `orc.dev`. A **read-only deploy key**
per repo is enough to check the root out; pushing is not needed to deploy, only to run agents there,
which is goal 3. Then: `/srv/orc.dev`, `git submodule update --init --recursive`, build the static
binary and the minimal image from `orc.dev/orc.man`, and run it with the existing volume and config
mounts. Two fwd1-specific traps: `docker rm -f` SIGKILLs the server and leaves `orc.man.lock` holding
pid 1, which a fresh container reads as live and crash-loops on — `docker stop`, then `rm`; and the
image is `scratch`, so there is no shell in it (`docker exec orc.man /orc.man token mint <name>`).

## Goal 3 — development of both projects from the phone

Settle the contradiction first: **an agent that commits and merges has to push**, so "fwd1 doesn't push"
cannot survive contact with running agents there. Everything else is downstream of where the authority
lives and who may write to it.

Then, in dependency order: orc.ai on fwd1 (docker socket, its own machine config, agent images built
there); the wrapper orc.man calls — an adapter of ours around the CLI, or an API added to orc.ai, your
call; events coming back into a conversation as an entry plus a push, with a **needs-a-person** bucket
that distinguishes "judge parked it" from "blocked" or the phone tells you nothing you didn't know;
and agent containers firewalled off the chat and the adapter **before** anything in this goal can merge
code — a coder container can already reach the chat instance, and prompt injection from a fake operator
message has already been observed and refused once.

## Driving this box

- Restart the server: `pgrep -x orc.ai | while read p; do kill -TERM "$p"; done`, then
  `cd ~ && setsid nohup /opt/orc.ai/orc.ai serve >> ~/.local/state/orc.ai/server.log 2>&1 &`. Log:
  `~/.local/state/orc.ai/server.log`.
- `orc.ai watch <ref>` ends at run boundaries; bound it with `timeout`. It also stops counting when a
  run "ends without submitting" — the ticket is sitting in `blocked`, so **re-send it**; this happened
  three times tonight on the timer ticket.
- The judge parks approved tickets into `blocked` and truncates ticket bytes into the decision (13 KB
  lost on one review). Read the reviewer's verdict before assuming a coder round was earned; when the
  reviewer says take it and the notes are nits, `task send <ref> commit`.
- `-race` cannot run in the agent image — no C toolchain. It is the operator's job on the merged tree,
  and it has found a real race there once. A green merge has never meant race-clean.
- Local dev instance is tmux `orcman`; restart = kill the session, `rm -f
  ~/.local/share/orc.man/orc.man.lock`, relaunch. Never `pkill -f` — the pattern matches the running
  shell's own argv.
