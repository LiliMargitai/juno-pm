# Prototype · Juno

> Module 2 · Prototype the Idea Worth Building. The working build that tests your idea, made with your build tool of choice.

## Prototype link

[Juno sprint draft (prototype)](https://lilimargitai.github.io/juno-pm/02-prototype/). One screen with sample RocketShip data. Built with Claude. Source: [index.html](index.html).

## What it demonstrates

**User:** the PM, the day before sprint planning, plus any pod lead who opens the brief cold.

**Screen:** the one-page sprint brief Juno drafts 7 days before planning: pod capacity bars, Needs your call, decision groups, the change list, the unsaved draft in the planning tool, and the Slack message Juno sends the PM through the Claude app.

**Testable assumption:** a teammate who wasn't part of the prep can tell, within two minutes and without explanation, what Juno proposes, why, and which decisions are theirs, and would review the draft in the meeting instead of rebuilding the plan.

Use case: **augmentation** (the team still decides; drafting the plan moves to Juno). Boring Killer, not Fake Good: it replaces a manual step that happens every sprint.

## Debrief

- **What worked:** The sprint at a glance portion got good feedback, since it can be used to easily visually display issues with the sprint that may be a bit harder to see with just a list of tickets or goals.
- **What broke / felt like a toy:** The term "rung" felt gimmicky and didn't feel like a usual term to use. There were too many sections below the sprint at a glance section, which made it a bit hard to follow or see what needed attention first. Also, the buttons in the "Planning tool: unsaved draft" section were never clickable.
- **What I'd change next pass:** I would use the term "rule" instead of rung and remove the term "ladder," which I have done now for the skill file. I'd simplify the page so that any issues with the sprint are clearly shown in priority order rather than via the current information overload. I would also remove obvious things like "Black line = pod capacity." which just clutter the page rather than provide any actual value.

**Evidence from a live test (Dec 04, 2026, real planning tool, sanitized):** Juno moved one ticket to the next sprint inside a Jira Plans plan through the browser. The change stayed unsaved, survived a page reload, appeared under "Changed by me", and didn't touch the ticket in Jira. Discarding it returned the plan to zero changes. That confirms the draft-only model works. It also showed two risks: Save sits one click from Discard, and one change took a few minutes, so Juno writes only the change list, not every ticket.

**Known limitation (short-term):** Jira Plans has no MCP or direct connection yet, so these edits go through the built-in browser in the Claude desktop app, which is slow and costly. Juno checks for a direct connection before every run and switches as soon as one exists; this is expected soon.

## Build prompt

**Role.** You are a front-end prototyper working with me, an AI Product Manager. I'm building Juno, a sprint draft planner for RocketShip's four engineering pods. Help me prove a teammate can read Juno's draft cold and review it in one meeting.

**Task.** Build one low-fidelity screen: the sprint brief for Sprint 19.

- Priority line at the top.
- Capacity bars per pod (carry-over, committed work, other planned, reserve) against a capacity line, with over-capacity called out.
- Needs your call: every decision, each with a suggested option and buttons to record the team's choice.
- Decision groups with the ladder rung each rests on, and flags.
- A change list with Keep / Override per move; overrides are counted as what Juno would log for its next run.
- A planning tool panel showing the unsaved draft, with Save and Discard disabled for Juno.
- A preview of the Slack message Juno sends the PM through the Claude app.

**Constraints.**

- Follow Juno's skill file: draft only, never save or discard, never assume a decision, every number traces to a named source, Needs your call is never capped.
- Use the RocketShip context docs (capacity note, roadmap, sales pipeline, strategy one-pager). Label numbers as illustrative.
- No live actions: nothing is sent, saved or run, and choices reset on reload.
- One self-contained HTML page.

**Format.** Plain language, short sentences, no emojis. Black and white with one mint accent. Works on a phone, with a mouse and with a keyboard.

## Skill file check

- Matches Format: Priority line, sprint at a glance, decision groups, full Needs your call list, flags, change list with the draft check, sources.
- Matches Constraints: Save and Discard are disabled; the sales promise (Slack notifications) and the board-date prototype are flagged, not added; the only message goes to the PM through the Claude app.
