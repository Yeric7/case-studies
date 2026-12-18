# Planning app for a Swiss ski school

ESS Gryon, Swiss Ski School. Paid engagement since September 2026, still running.
I was product owner and designer, and built it with AI coding agents (Claude Code and Codex).
The full design case study is on [yeric.ch/projects/ess-gryon](https://yeric.ch/projects/ess-gryon).

## The problem

The school planned its instructors in software made for booking rooms: an instructor was a "room", a lesson a "booking". Students, levels and phone numbers went into free-text fields. A group lesson shared by several families had one "paid" checkbox. Orders from the website arrived by email and were typed in again by hand.

In a peak week (February 2026) that meant 30 instructors and 469 planning slots.

## What I built

An installable web app (PWA), with no AI inside it.

The office gets a drag-and-drop planning grid, a queue of things to handle (requests, absences, conflicts, payments), one record per family across seasons, group classes split by level, instructor management, prices, timesheets and an audit log.

Instructors use it on their phone. They see their own schedule, with an offline copy of the day, their students, a roll call and their availability.

## Decisions

The office knew the old grid by heart, so the new one keeps its layout and colours. The change is underneath: the catch-all text fields became real records for families, students, lessons, group weeks and payments.

The director's first review produced 25 complaints. Traced back, they came from five causes. Group lessons, for example, did not exist as an object, and one lesson had three different screens. Fixing the causes changed the navigation and the data model.

Before the office entered real families, a second model reviewed the data model. It found three competing ways of storing a client, and an age stored where a birth date belonged. We rebuilt the model at that point, while it was still cheap to do.

Security is sized for a ski school: accounts by invitation only, two-factor login for the office, instructors who see only their own lessons and students, GPS data removed from photos, hosting in the EU.

## Working with the agents

One thread kept the project context. Separate threads handled topics such as the data model or the design system, and build agents worked on my machine. The agents had written rules, as a developer joining the project would: a naming glossary, 11 architecture decision records, a typed API contract, automated tests and CI. A different model reviewed the code and the data model, read-only. Deploys, merges and deletions needed my approval, and demos never used real data.

I decide, test and direct. I don't review the code line by line.

## Status

In service for the 2026–27 season, used by the office, the director and more than 36 instructors.

## What I learned

The product was the data model more than the screens. I also learned that an agent asked to design without looking at the live app invents features with complete confidence. Since then, every mockup starts from the live app.

*Screenshots use fictitious data. The code is private; I can demo it in an interview.*
