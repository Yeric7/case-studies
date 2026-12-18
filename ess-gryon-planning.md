# Planning app for a Swiss ski school

**Client** ESS Gryon, Swiss Ski School · **Since** September 2026, paid engagement, ongoing
**Role** Product owner and designer. Built by directing AI coding agents (Claude Code, Codex).
**Full design case study** [yeric.ch/projects/ess-gryon](https://yeric.ch/projects/ess-gryon)


## Problem

The school planned its instructors in room-booking software. An instructor was a "room", a lesson a "booking". Students, levels and phone numbers lived in free-text fields, and a group lesson for several families had a single "paid" checkbox. Web orders arrived by email and were typed in again by hand.

A peak week (February 2026): 30 instructors, 469 planning slots.

## What I built

An installable web app (PWA), with no AI inside.

- **Office:** drag-and-drop planning grid, a "to handle" queue (requests, absences, conflicts, payments), one record per family across seasons, group classes split by level, instructors, prices, timesheets, audit log.
- **Instructors, on their phone:** their own schedule with an offline copy of the day, student cards, roll call, availability.

## Decisions that shaped it

- **Keep the gesture, replace the field.** The office knew the old grid by heart. The new grid keeps its layout and colours and replaces the catch-all fields with real objects: family, student, lesson, group week, payment.
- **25 feedback points, 5 causes.** The director's first review produced 25 complaints. Traced back, they came from five causes, for example: group lessons did not exist as an object, and one lesson had three different screens. Fixing the causes changed the navigation and the data model.
- **Fix the data model before real data.** A review by a second model found three competing representations of a client and an age stored instead of a birth date. Rebuilt before the office entered real families.
- **Proportionate security.** Invite-only accounts, two-factor login for the office, instructors see only their own lessons and students, GPS metadata removed from photos, EU hosting.

## How I worked with the agents

- One thread holds the project context; specialised threads per topic; build agents on my machine.
- Written rules for the agents, as for a developer: naming glossary, 11 architecture decision records, typed API contract, automated tests, CI.
- Code and data model reviewed read-only by a different model than the one that wrote them.
- Nothing irreversible without my approval: deploys, merges, deletions. No real data in demos.

I decide, test and direct. I do not review the code line by line.

## Status

In service for the 2026–27 season, used by the office, the director and more than 36 instructors.

## What I took from it

- The product was the data model, not the screens.
- An agent that designs without reading the real product produces fiction with a lot of confidence. Every mockup now starts from the live app.

*Screenshots use fictitious data. Code is private; demo on request.*
