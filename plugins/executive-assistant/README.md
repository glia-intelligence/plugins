# Executive Assistant

Build a personalized AI executive assistant tailored to how you work. Interviews you, connects your tools, and generates a custom EA skill with scheduled tasks for morning briefs, end-of-day digests, and weekly reviews.

## What it does

This plugin builds someone their own personal AI executive assistant — not a generic one, but a custom EA skill tailored to exactly how they work, what they care about, and what tools they use.

## How it works

The plugin guides users through five stages:

1. **Interview** — learns who the user is and their preferences across email management, calendar management, meeting transcripts, and task management. Captures preferred cadence and output formats.
2. **Connector setup** — connects Gmail, Google Calendar, Fireflies/Granola, Slack, and any other tools the user needs.
3. **Build the EA skill** — generates a personalized `executive-assistant` skill with the user's exact preferences baked in.
4. **Scheduled tasks** — sets up automated routines (morning brief, end-of-day digest, weekly review) that run the EA skill on a cadence.
5. **Test and hand off** — runs a live test, iterates on feedback, and delivers the packaged skill.

## Usage

Use the `/build-ea` command or say things like "I want an EA", "help me manage my day", "morning brief", "email triage", or "meeting summaries".

## Skills

- **build-executive-assistant** — the EA builder skill

## Version

0.1.0
