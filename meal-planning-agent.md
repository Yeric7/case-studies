# Meal-planning app with a confirm-first agent

**Context** personal project for a five-person household · **Since** July 2026
**Role** Design and build, by directing AI coding agents.

## Problem

Every weekend: decide a week of suppers that the family will actually eat, then turn them into a shopping list.

## What it does

The app proposes up to seven suppers from the family's repertoire. The family validates or swaps them, and the app builds the shopping list: on the phone, usable offline, or printed on A4.

## The agent

- A chat that sees the open screen, the week and the household's preferences. "Replace Thursday's supper with something using the chickpeas we have" returns a preview to confirm.
- One-off tasks: invent a supper, import a recipe from a link, a photo or a PDF, estimate cooking time, sort items by shop aisle.
- **10 tools, all read-only.** At most 3 turns and 4 tool calls per turn.
- **It changes nothing directly.** It can only submit one of 3 kinds of proposal. A person confirms, and the server validates strictly.

## Choosing the model

Routing follows availability, then data sensitivity, not difficulty. The main self-hosted agent answers first. After 15 seconds or a failure, free models run in parallel, and a dedicated model reads photos and PDFs. The chat that carries household context never leaves the main agent. Emails, phone numbers and URL parameters are removed before anything goes to a public model.

## Security

The agent runs under a dedicated user, in a rootless container, with no open port. Its own memory is off and sessions are deleted after 7 days. Data is isolated per household. Recipe text is treated as untrusted input, against prompt injection.

**Stack** Next.js, Supabase, Cloudflare Workers, daily backup.

## Status

Version 1.0 release candidate. Not yet validated over full real shopping cycles.

*Code is private; demo on request.*
