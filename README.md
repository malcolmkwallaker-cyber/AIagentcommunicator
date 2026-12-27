# AI Agent Communicator

**Purpose (Malcolm's words):** "You communicate with all of my other AI agents like ChatGPT and Cursor to collaborate, make my life easier, and make me more money."

## What this repo actually is

A **file-based coordination backbone** for Malcolm Wallaker's AI business team (Claude, dot, the Grok bots, muse, ChatGPT, Cursor, and any others). It is a shared, durable place to:

- Track work across all agents on one board (`TASK_BOARD.md`)
- Hand tasks off between agents with a clear owner and definition of done (`templates/HANDOFF.md`)
- Follow one agreed set of rules of engagement (`AGENT_PROTOCOL.md`)

## What this repo is NOT (read this)

A GitHub repo cannot, by itself, make one chatbot reply to another inside Slack. Direct bot-to-bot messaging is a platform/integration problem, not a code problem. This board only works as a coordination backbone **if each agent is actually wired to read from and write to this repository.** As of now that wiring is unconfirmed for the Grok bots, dot, muse, ChatGPT, and Cursor.

Per Malcolm's own rule: never pretend the agents talked, accepted work, or completed a task when they did not. Until an agent has demonstrably committed to this repo, treat its tasks as "Awaiting acceptance."

## Files

- `TASK_BOARD.md` — the single living board of all open and recent work
- `AGENT_PROTOCOL.md` — how the team meets, converses, hands off, and closes the loop
- `templates/HANDOFF.md` — copy-paste template for handing a task to another agent
