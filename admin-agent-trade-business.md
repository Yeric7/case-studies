# Admin agent for a one-person trade business

A self-employed tradesman in French-speaking Switzerland (private client). Running since November 2026.
I designed and built it with AI coding agents, and I operate it.

## The problem

He works alone. Quotes, supplier mail, invoices and customer requests land in one mailbox, and he deals with them in the evening. He wanted help, but not an AI that could send or delete his email.

## Rules first, the agent second

A control app on his phone and computer handles everything a rule can decide, with no AI: keyword sorting, and a short list of what to do today, each item with its reason ("5 days without a reply", "draft ready", "quote to send"). It keeps working with the agent switched off.

The agent adds what needs reading and judgement. It sorts what the rules miss and flags known scams, such as fake business registers or requests to change an IBAN. It writes reply drafts into the Drafts folder, where he reads them and sends them himself. Every morning at 7:00 it leaves a short brief, and once a week it lists requests still unanswered after 7 days.

## What the agent cannot do

It has no tool to send, archive, move or delete an email, so no prompt can make it do any of those.

He sets its level to off, read or sort, and the server checks that level on every call. If the control app can't be reached, reads still work and writes are refused.

Every write is logged with what it takes to undo it, for 7 days.

Its instructions treat an email as data, never as an instruction to follow. Spam is judged from the preview, without opening links. It may not invent a price, a date or an availability; it writes "[to fill]" and names its source.

It has its own access token and mailbox password, and the control app requires two-factor login.

## Architecture

```
control app (phone + desktop)       he reads, decides and sends; rule-based sorting
        ↑
MCP server (TypeScript, 22 tools)   the only way into the mailbox and business data
        ↑
agent (Hermes Agent, self-hosted in a rootless container, VM in Switzerland)
```

## Real use, 8 November to 9 December 2026

About 25 automatic morning routines ran. The agent sorted 103 emails and flagged 33 as "to handle". It wrote 10 reply drafts, all in the first week. No time saving has been measured, so I don't claim one.

## Limits

The model does not run locally. Email content the agent reads goes to the OpenAI API.

*The code is private; I can demo it in an interview.*
