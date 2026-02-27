# Workflow Automation

Discover, prototype, and automate any workflow using Claude Cowork. Walks users through process mining, connector setup, hands-on prototyping, and skill building — end to end.

## What it does

This plugin is a workflow automation consultant. It sits down with someone, understands how they work, figures out what can be automated, and builds it for them. The output is a tested, reusable skill and optional scheduled tasks.

## How it works

The plugin guides users through four phases:

1. **Discovery** — interviews the user to extract their process, tribal knowledge, and edge cases. Works whether the user knows exactly what to automate or needs inspiration.
2. **Connector setup** — maps the workflow to Claude's connectors and tools (Gmail, Slack, Jira, Chrome, etc.). Includes a full connector and plugin directory as reference.
3. **Prototyping** — autonomously automates the workflow. Writes code, operates Chrome, inspects APIs, pulls and analyzes data. Shows results for validation along the way.
4. **Build** — packages the tested automation into a reusable skill with optional scheduled tasks for recurring workflows.

## Usage

Use the `/automate` command or just describe a workflow you want to automate. The skill triggers on phrases like "I want to automate...", "I do this every week and it's tedious", "help me build a workflow", or any description of a repetitive process.

## Skills

- **automate-workflow** — the core automation consultant skill

## Version

0.1.0
