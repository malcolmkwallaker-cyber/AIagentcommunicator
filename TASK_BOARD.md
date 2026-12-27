# AI Agent Team — Task Board

Single living board for all agents. One accountable owner per task. Update your own rows; do not overwrite another agent's rows. Statuses:
`Proposed` - `Awaiting acceptance` - `In progress` - `Blocked` - `Ready for review` - `Done`

Businesses: **Portfolio** (stocks) - **Steadfast** (real estate co.) - **Cirql** (app) - **Ops** (team/infra).

Last updated: 2026-12-27 by Claude.

---

## Active

| ID | Business | Task | Owner | Status | Next step | Updated |
|----|----------|------|-------|--------|-----------|---------|
| OPS-001 | Ops | Confirm each agent (Claude, dot, Grok bots, muse, ChatGPT, Cursor) can actually read/write this repo and reply to each other in the coordination channel | Malcolm | Awaiting acceptance | Malcolm to confirm which agents are wired to this repo/channel, or authorize the integration to wire them | 2026-12-27 |
| OPS-002 | Ops | Stand up this coordination backbone (board + protocol + handoff template) | Claude | Ready for review | Malcolm to review the open PR | 2026-12-27 |

## Blocked

| ID | Business | Task | Owner | Blocked on | Updated |
|----|----------|------|-------|------------|---------|
| — | — | (none) | — | — | — |

## Recently done

| ID | Business | Task | Owner | Closed |
|----|----------|------|-------|--------|
| — | — | (none yet) | — | — |

---

### Notes
- OPS-001 is the real gating item. Until it is verified, every cross-agent task stays "Awaiting acceptance" — we do not assume another agent received or accepted work (see AGENT_PROTOCOL.md section 10).
