# Meal-planning app with an agent that proposes changes

Personal project for a household of five, since July 2026.
I designed and built it with AI coding agents.

## The problem

Every weekend someone has to choose a week of suppers the family will actually eat, then turn them into a shopping list.

## What it does

The app proposes up to seven suppers from the family's own repertoire. The family keeps or swaps them, and the app builds the shopping list, which works offline on a phone or prints on A4.

## The agent

The chat sees the open screen, the week and what the household likes. If you ask it to "replace Thursday's supper with something using the chickpeas we have", it shows a preview to confirm. It also handles one-off jobs: inventing a supper, importing a recipe from a link, a photo or a PDF, estimating cooking time, and sorting the list by shop aisle.

Its 10 tools are all read-only, and it gets at most 3 turns of 4 tool calls each. To change anything it has to submit one of 3 kinds of proposal. A person confirms it, then the server checks it against its rules before saving.

## Choosing the model

Model routing depends on availability first and data sensitivity second, ignoring task difficulty. The main self-hosted agent answers first. After 15 seconds or a failure, free models run in parallel, and a separate model reads photos and PDFs. Chats that carry household context never leave the main agent, and emails, phone numbers and URL parameters are removed before anything goes to a public model.

## Security

The agent runs under its own user, in a rootless container, with no open port. Its built-in memory is off and sessions are deleted after 7 days. Each household's data is kept apart, and recipe text is treated as untrusted input because it can carry prompt injection.

Stack: Next.js, Supabase, Cloudflare Workers, daily backup.

## Status

Version 1.0 release candidate. It has not yet been tested over several real weeks of shopping.

*The code is private; I can demo it in an interview.*
