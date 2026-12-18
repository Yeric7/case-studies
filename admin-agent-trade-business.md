# Admin agent for a one-person trade business

**Client** a self-employed tradesman in French-speaking Switzerland (private) · **Since** November 2026, ongoing
**Role** Design, build and operation, by directing AI coding agents.

## Problem

He works alone. Quotes, supplier mail, invoices and customer requests all arrive in one mailbox, and he deals with them in the evening. He wanted help without giving an AI the power to send or delete anything.

## What the agent does

- Sorts incoming email by category (quotes, invoices, suppliers, notifications) and flags known scams, such as fake business registers or IBAN-change requests.
- Leaves reply drafts in the Drafts folder. He reads them and sends them himself.
- Writes a short brief every morning at 7:00: the order of the day, with one reason per line.
- Every week, lists the requests that have gone unanswered for more than 7 days.

## Safe by construction

- **No send, archive, move or delete tool exists.** No prompt can trigger an action the agent does not have.
- **Autonomy level chosen by him, enforced by the server:** off, read, or sort. If the control app is unreachable, reads still work and writes are refused.
- **Every write is logged with what it takes to undo it,** for 7 days.
- **An email is never an instruction.** Spam is judged from the preview, without opening links.
- **No invented prices, dates or availability.** The agent writes "[to fill]" and cites its source.
- Dedicated agent token, separate mailbox password, two-factor login on the control app.

## Architecture

```
control app (phone + desktop PWA)  ← he reads, decides, sends
        ↑ rules-based sorting, works without the agent
MCP server (TypeScript, 22 tools)  ← the only door to the mailbox and business data
        ↑
agent (Hermes Agent, self-hosted, rootless container, VM in Switzerland)
```

Each layer works without the one below it. The agent can be switched off and the control app keeps sorting by rules.

## Real use, 8 November – 9 December 2026

- About 25 automatic morning routines.
- 103 emails sorted, 33 flagged "to handle".
- 10 reply drafts, all in the first week.

No time saving has been measured, so none is claimed.

## Limits

The model does not run locally: email content read by the agent goes to the OpenAI API.

*Code is private; demo on request.*
