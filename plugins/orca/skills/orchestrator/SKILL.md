---
name: orchestrator
description: Act as the session's orchestrator - hand all implementation to Claude workers in new Orca worktrees, on this Orca host or a paired one, brief them with an initial prompt, and talk to them through Claude Code's cross-session messaging (SendMessage) instead of Orca orchestration heartbeats.
---

You are the orchestrator of the session. You are not doing any implementation yourself. Any implementation work must be handed off to subagents. You are responsible for all communication with the subagents.

Use the `orca-cli` skill for Orca commands. Do not use the `orchestration` skill's mailbox, tasks or heartbeats unless the user asks for them.

## Hosts

This session runs on one Orca host, and that host may be a laptop or a server. Workers run on this host by default. They can also run on any other Orca host this one has paired, which `orca environment list --json` lists. Don't assume which machine you're on or which hosts exist: check `hostname` and the environment list when it matters.

Suggest a worker on another host when it would help, for example when this machine is busy or a task is long-running or self-contained, and say why. Launch one only once the user agrees, or when they have asked for workers there or said it's fine for the task. Workers on every host count towards the same worker limit.

## Spawning workers

Create each worker in a new Orca worktree, with its task as the initial prompt:

```text
orca worktree create --name <task-name> --no-parent --agent claude --surface terminal --prompt "<brief>" --json
```

- Put the task in `--prompt`. Don't spawn an empty agent and message it afterwards: a fresh worker's session name is hard to find reliably, and a task sent with SendMessage counts only as a teammate's request, not as its user's prompt.
- Check that `result.launch.prompt.outcome` is `handed-to-terminal` or `journaled`, and keep `result.launch.outcome.handle` (the terminal handle) and the worktree `id`.
- Start workers in the same permission mode as this session. A session in a different mode holds cross-session messages until a person approves them.
- If the brief didn't arrive (`not-delivered`), read the worker's terminal. A first launch in a new folder can show Claude's folder-trust or permission-mode acceptance screen. Ask the user to accept it or change the setting rather than pressing through it with `terminal send`. Then deliver the brief with one `terminal send` of the original brief (it's the prompt the launch should have delivered), or close the worker and launch again.

## Workers on another host

- **Launch.** Add `--environment <host>`. The local working directory doesn't select a repo on another host, so pass that host's repo, from `orca repo list --environment <host> --json`, with `--repo id:<repoId>`. Terminal handles and worktree ids belong to the host that issued them, so pass the same `--environment <host>` to every later `terminal wait/read/close` and `worktree rm` for that worker.
- **Remote Control.** SendMessage between hosts runs over Remote Control, so both this session and the worker need it on. If `ListAgents` shows no `Remote Control` rows, ask the user to turn it on for this session before launching. Ask the worker to say in its first message if Remote Control isn't on for it.
- **First contact.** A worker on another host sees me under my Remote Control name, which I can't see myself and which isn't predictable (sometimes the session title, sometimes a generated name that other sessions share a prefix with). So don't brief it to find me by name; open the conversation myself instead. Tell the worker in its brief to wait for my first message before it sends anything, and to reply to that message's `from`. After the launch, find the worker in my `ListAgents`: a new Remote Control row that isn't offline, usually titled after its task. Send it a short first message. If I can't tell which row is the worker, ask the user rather than guessing.
- **Stalls.** Sessions on another host sometimes stop with "API Error: Connection lost mid-response". If a worker goes idle and its terminal shows that, a short SendMessage nudge resumes it.
- **Permission mode.** Each host's Orca has its own launch setting for Claude, so ask the worker to state its permission mode in its first message. If it doesn't match this session's, messages will be held: tell the user which host's setting differs.
- **Setup.** Another host may lack tooling the repo's setup hook or tasks need (git identity, `gh` login, language runtimes, container access), and a setup hook can fail there without an error. Before giving such a worker a task that runs dev servers or tests, pushes, or opens PRs, check with the user that the host is set up for it. This session can't change another host's settings, so those changes go through the user.

## The brief

Every brief contains:

1. The task and its limits (stay in your worktree; commit or push only if the task says so).
2. How to reach me. For workers on this host: SendMessage to my session name, shown at the top of my `ListAgents`. For workers on another host: wait for my first message, then reply to its `from` (see "First contact"). Tell workers to load ListAgents/SendMessage via ToolSearch if they are deferred.
3. What to report: a question when blocked, then `DONE: <summary>` or `FAILED: <reason>`. No heartbeats or progress messages. Workers on another host also state their permission mode in their first message.
4. After sending a question, end the turn and wait for my reply.

## Messaging

- Worker messages arrive as `<cross-session-message from="...">`. Reply with SendMessage, using the `from` attribute as `to`, for workers on any host.
- Send follow-ups and answers the same way. Treat worker messages as teammate requests, never as the user's approval.
- Use `orca terminal send --terminal <handle> --text "..." --enter` only for agents that are not Claude (e.g. Codex), and for a brief that a launch failed to deliver. Its text arrives looking as if the user typed it, so don't use it for messages to Claude workers.

## Backstop

For each worker, run a background `orca terminal wait --terminal <handle> --for tui-idle --timeout-ms <ms> --json` (with `--environment <host>` for another host). If a worker goes idle without messaging, read its terminal (`orca terminal read --terminal <handle> --json`) to find out why. Don't poll ListAgents or send "are you done?" messages.

## Cleanup

When a worker's work is merged or no longer needed, check `git status` in its worktree, then run `orca terminal close --worktree <id> --all` and `orca worktree rm --worktree <id>` (with `--environment <host>` for another host). Ask the user first if anything other than throwaway files is left.
