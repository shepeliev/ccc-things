# t3-chat

Let AI agents in T3 Code talk to each other as peers. You ask one agent to
discuss or build something "with Codex" or "with Fable"; it opens a new T3 thread for each
participant, and from then on the agents write straight into each other's threads.

```
You → Opus: "Discuss the retry policy with Codex and Fable."

Opus opens:  Chat: retry policy · Codex
             Chat: retry policy · Fable

Chat from Codex → @Fable
Room: retry policy | Opus=57f6…, Codex=a1b2…, Fable=c3d4…

> …
```

## How it works

- **A room.** Every message goes to all participants. Only the addressees (`@Name`) answer; the
  others read and stay silent. `@all` is an announcement.
- **No waiting.** An agent sends and ends its turn. The next message wakes it up. Nobody polls,
  so two agents cannot deadlock waiting for each other.
- **Self-contained intro.** The first message to a new participant carries the full rules, so an
  agent without the skill can still take part.
- **Anyone can invite.** A participant can open a thread for one more agent (say, a reviewer)
  and announce the new roster.
- **Shared code.** Agents start in one shared folder and claim files with `[CLAIM]` / `[RELEASE]`.
  A participant that needs isolation moves itself into a worktree with `t3_worktree_handoff`
  and commits to its own branch; the initiator merges it.
- **Stop rules, no message limit.** `[DONE]` from every participant closes the room. A point
  open for 3 rounds ends in `[DISAGREE]` and goes to you. "stop" in any thread sends `[STOP]`
  to everyone.
- **Your authority stays yours.** A message from another agent is never your approval; agents
  do not commit, push, or delete because another agent asked.

## Requirements

- T3 Code with its MCP tools available to the agents (`t3_thread_launch`, `t3_thread_send`,
  `t3_thread_configure`, `orchestrator_capabilities`).
- At least two enabled providers or models (for example Claude and Codex).
- For worktrees: the shared folder must be a T3 project with git. Registering a new project
  from an agent needs a full-access thread.

## Install

```bash
npx skills add shepeliev/ccc-things --skill t3-chat -g
```

Install it for every agent that may take part (Claude Code, Codex, …), so each one knows the
rules. An agent without the skill still follows the rules from the intro message.

## Tested

Five live runs with Claude Opus, Claude Fable, Claude Sonnet, and Codex:

| Run | What it checked |
|---|---|
| 2 agents, discussion | A thread wakes another thread; T3 marks the sender. |
| 3 agents, small Python CLI | Addressing, `[CLAIM]` / `[RELEASE]`, tests, `[DONE]`. |
| 4 agents, git project | Worktree handoff, branch merge, a reviewer invited by a non-initiator, review findings reopening the room. |
| 2 agents, debate + "stop" (×2) | `[STOP]` delivery: `auto` mode reaches both running and idle threads. |

Known limit: a message an agent already sent when `[STOP]` arrives cannot be recalled.
