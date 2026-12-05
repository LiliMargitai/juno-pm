# AI PRD · Juno

> Module 3 · Write an AI PRD Engineers Can Build from. The AI product requirements doc specifying all six harness surfaces for Juno's sprint draft planner. Scenario: RocketShip.

## Problem & user

**User:** the RocketShip AI PM who runs sprint planning for four engineering pods (Platform & Infra, Security & Compliance, Data Pipeline, App & Frontend), and the pod leads who review the plan.

**Problem:** sprint planning is rebuilt from scratch every 3 weeks. Capacity, carry-over, hard deadlines (SSO for Acme Corp by Oct 1), pod constraints (no new reporting-database load until sharding ships) and promises made outside product (Slack alerts sold to Acme, a CEO's board-date AI prototype) live in different places. Conflicts surface in the planning meeting itself, and the PM spends hours assembling a plan the team then has to decode.

**Candidate:** Juno drafts each pod's next sprint 7 days before planning, explains every decision by the rule it rests on, lists every decision only the team can make, and places only the proposed moves (plus placeholders for work with no ticket yet) as unsaved changes in the planning tool. The team reviews and commits in one meeting.

## Known limitation

The planning tool (Jira Plans) has no MCP or direct connection yet. Until it does, Juno makes plan edits through the built-in browser in the Claude desktop app, driving the planning tool's own screens. That works (see the Dec 04, 2026 live test) but is far slower and more expensive than a direct connection: each change takes a few minutes, which is why the run limits and hourly pause below matter so much today. Juno checks for a direct connection at the start of every run and uses it as soon as one exists. This limitation is expected to be short-lived.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Capacity record, issue tracker (current + next sprint, backlog), roadmap, strategy one-pager, engineering capacity note, sales pipeline, sprint calendar, override log. All required: if any is missing, the run stops. |
| 02 Tools | Check for a direct planning-tool connection · read the eight sources · read the committed sprint after planning · draft the brief · draft unsaved moves and placeholders in the planning tool · read back the planning tool's draft list · notify the PM through the Claude app in Slack. |
| 03 Loop | Three runs per sprint: draft (7 days before planning), cutover (before planning), comparison (after planning, read-only). Up to 100 planning-tool changes per run, with a Slack notice to the PM at 25, 50 and 75. Pauses every hour for the PM's go / no go. Stops on a missing source, a failed verification, repeated tool failures, or the cost ceiling. |
| 04 Memory | Team scope: run records (including the full proposed sprint) and the override log, filled by the comparison run, active for 6 sprints, then archived (kept, not used to calibrate). Human decisions always outrank Juno's proposals. |
| 05 Permissions | read auto · draft auto · write blocked · send auto to the PM only, through the Claude app; blocked for anyone else. |
| 06 Verification | Every number reconciles to its source, every move passes the pod constraints and ladder, and the planning tool's draft list matches the change list exactly, before the final notice goes out. |

## 01 Context · Data Requirements

- **Required sources (all of them):**
  - **Capacity record** (written once per sprint at closeout by the capacity run): capacity in SP per pod, rolling SP/day, time off per person, holidays, reserve size, expected carry-over. Juno only reads it and never computes capacity itself, so there is one number and no drift.
  - **Issue tracker:** tickets open in the current sprint, tickets staged in the next sprint, and the estimated backlog for all four pods.
  - **Product roadmap (Q3/Q4):** committed initiatives with dates, and planned work marked not committed.
  - **Strategy one-pager:** the P0–P3 framework, including each level's "explicitly excludes" lines. This is the rule for rung 4 of the ladder.
  - **Engineering capacity note:** what each pod can and cannot take on this quarter.
  - **Sales pipeline snapshot:** deals and renewals with dated blockers (Acme Corp SSO by Oct 1, Pearson Co renewal in 45 days, Initech expansion contingent on export reliability).
  - **Sprint calendar:** the shared reference for sprint names, dates and ceremonies. All three runs are scheduled from it.
  - **Override log:** what the team changed in previous drafts, and why.
- **Deliberate exclusions:**
  - **Raw Slack channels and call notes.** Promises found there (e.g. "real-time Slack alerts" for Acme) are exactly the inputs Juno must not treat as commitments. Juno sees them only if they reach the roadmap or pipeline snapshot, and then flags them.
  - **Individual performance data or per-person velocity.** Capacity is planned per pod; ranking people is not Juno's job and would erode trust.
  - **AI summaries of meetings.** Raw sources only.
- **SLA of truth:** every source is read live at the start of each run. The draft run happens 7 days before planning; the cutover run refreshes carry-over on the sprint's last day; planning happens on the next sprint's first day; the comparison run reads the committed sprint the day after. A change made between runs appears in the next run, not in between.
- **When a source is unreachable, missing or stale:** the run stops before any drafting or planning-tool edit, and Juno sends the PM an immediate Slack notice naming the source and what's wrong (e.g. "Capacity record for Sprint 19 not found"). No partial brief. A plan built on a missing input costs a full run and a meeting to undo; stopping early costs one notice and a re-run once the PM fixes it.

## 02 Tools · System Capabilities

- **The verb list:**
  - `check_planning_connection()`: read. Runs first. Returns whether a direct connection (MCP) to the planning tool is available; if not, plan edits go through the built-in browser in the Claude desktop app.
  - `read_capacity_record(sprint)`: read
  - `read_sprint_tickets(sprint)` / `read_backlog(pods)`: read
  - `read_doc(roadmap | strategy | capacity_note | pipeline | sprint_calendar)`: read
  - `read_override_log(last_n_sprints)`: read
  - `draft_brief(sprint, content)`: draft (saved to the running brief doc)
  - `draft_plan_change(ticket, from_sprint, to_sprint)`: draft. Creates an unsaved change in the planning tool's scenario, sprint field only. Uses the direct connection when available, otherwise the built-in browser in the Claude desktop app.
  - `draft_placeholder(sprint, pod, title, source, sp | null)`: draft. Creates an unsaved placeholder item in the planning tool's scenario for committed work that has no ticket yet. Titled "[Placeholder] …", linked to the roadmap line it comes from. If no estimate exists, SP is left empty and sizing goes to Needs your call.
  - `read_plan_draft_list()`: read. Used to verify the draft matches the change list.
  - `read_committed_sprint(sprint)`: read. Comparison run only. Reads the committed sprint from the capacity record's post-planning snapshot, so there's one record of what was committed and no drift.
  - `write_override_log(entries)` / `save_proposal(sprint, proposal)`: draft. Juno's own memory only; never touches the tracker or the plan.
  - `notify_pm(text)`: send, through the Claude app in Slack, to one fixed recipient (the PM). Used for missing inputs, the 25 / 50 / 75 change notices, the hourly go / no-go check, escalations, the end-of-run summary, and the comparison run's keep rate.
- **Deliberate omissions:**
  - **No `save_plan()` or `discard_plan_changes()`.** Saving commits scope for four pods; discarding can wipe changes a teammate made. Both stay with the team, after the meeting. The live test showed Save sits one click from Discard in the planning tool, so the agent never opens that path.
  - **No ticket writes** (`create_ticket`, `update_estimate`, `assign`, `transition`, `set_sprint` on the ticket itself). Placeholders exist only as unsaved items in the plan until the team saves them; changing tickets directly would bypass the review the meeting exists for.
  - **No `post_to_channel()` or messages to anyone but the PM.** A draft plan posted to a team channel reads as a decision.
  - **No placeholders for unscoped asks.** Placeholders are only for roadmap-committed or dated work. Asks like the Slack alerts or the AI prototype become flags, not placeholders.

## 03 Loop · AI Costs & Latency

- **Run limits:**
  - **Planning-tool changes:** up to 100 per run (moves plus placeholders). At 25, 50 and 75, Juno sends the PM a Slack notice with the count so far and the pods involved, so a complicated plan is visible while it's being built. At 100 it stops editing, saves the brief with the full change list, and notifies the PM.
  - **Hourly pause:** every hour the run is going, Juno pauses, sends the PM how far through the change list it is (% of changes applied), and waits for "go" or "no go". Go: it continues until the next hour or the end of the run. No go: it stops editing and saves the brief with applied and not-yet-applied changes marked. It never discards what's already drafted.
  - **No fixed tool-call count.** The number of calls follows the size of the plan, so a fixed count would cut off big plans for no reason. Runaway loops are stopped by the guards below instead.
- **Escalation trigger (stop and notify the PM):**
  - A required source is missing or stale.
  - The same tool call fails twice in a row, or the same ticket is edited twice in one run.
  - Verification fails after one retry.
  - The run reaches its cost ceiling.
  - Two sources contradict each other and the allocation depends on which wins (e.g. the strategy says permission errors are P0, the roadmap puts the permissions overhaul in Q4). Juno lists it under Needs your call instead of choosing.
- **Latency and cost target:**
  - **Planning-tool edits set the pace.** Until a direct connection exists, edits go through the built-in browser in the Claude desktop app; in the live test one edit took a few minutes including checks, so a large plan can run past an hour. A direct connection should cut this to seconds per change. The hourly pause puts that decision with the PM instead of letting the run continue unseen.
  - **Cost:** to be set from measurement, not guessed. The first shadow run records tokens and cost per read, per planning-tool change and per run, on the browser path. The ceiling is re-measured once a direct connection is in use, since browser edits are the main cost today. The ceiling is then set at 1.5× the measured cost of a 100-change run, and reviewed after three runs.
  - _An earlier draft gave a $3-per-run target and a 30-minute run. Those were estimates without measurement and have been removed._

## 04 Memory · Data Requirements

- **What persists, at what scope:**
  - **Run record (team scope):** the brief, the full proposed sprint per pod, the change list, placeholders created, the verification result and the sources' timestamps, one per run.
  - **Override log (team scope):** written by the comparison run the day after planning. For each proposed move, placeholder or suggested option: kept, changed, removed by the team, or added by the team, with the reason if one was recorded. The keep rate (share of proposed moves kept unchanged) is calculated from it.
  - **Never kept:** individual performance, call notes, Slack messages, or anything about a person beyond pod membership and days off.
- **Expiry and archive:**
  - Run records and overrides stay active for 6 sprints (about 4 months). Juno reads only the active ones, so old team habits don't steer new plans.
  - After 6 sprints they move to an archive with the brief, change list and overrides for each sprint. The archive is kept and searchable for retros and audits, but Juno doesn't use it to calibrate.
  - Capacity history lives in the capacity record, not in Juno's memory.
- **Write rules:** the team's committed plan is the final state. Juno's proposal is kept beside it for the override log, marked superseded. Juno never rewrites a human decision, and a correction from the PM outranks anything Juno inferred.

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | auto |
| draft | auto |
| write | blocked |
| send | auto to the PM only, through the Claude app in Slack; blocked for any other recipient |

**Justification:**

- **Read is auto:** the blast radius is wasted tokens.
- **Draft is auto, including unsaved moves and placeholders in the planning tool:** a draft scenario change doesn't touch any ticket until a person saves it, and it can be discarded. The live test confirmed the ticket stayed unchanged in the tracker while the draft existed.
- **Write is blocked:** saving the plan, creating real tickets or changing a ticket commits scope across four pods and changes people's work. That's the decision the meeting exists for.
- **Send is auto to the PM only:** notices from the Claude app reach the PM as real Slack notifications and have no external blast radius. Any other recipient is blocked, because a draft plan reaching a pod or customer reads as a commitment.

## 06 Verification · AI Testing & Measurement

- **The check before output ships:**
  - **Numbers reconcile:** each pod's planned SP equals carry-over + committed + other + reserve, and capacity matches the capacity record exactly.
  - **Tickets are real:** every ticket in the change list exists in the tracker, and its SP matches the tracker's estimate. Every placeholder links to the roadmap line it covers.
  - **Constraints hold:** no move puts work on a pod the capacity note rules out, and nothing is added that isn't on the roadmap or in the backlog.
  - **Ladder is shown:** every move, placeholder and decision group names its rung; every tie the ladder can't settle appears under Needs your call, uncapped.
  - **Draft matches:** after editing, the planning tool's draft list has exactly the moves and placeholders in the change list, no more, no fewer.
  - **Private data:** the brief and notices name people only as pod members and days off; no reason for leave, no health, performance or personal detail.
  - **Fair treatment:** every move rests on a ladder rung that applies the same way to every pod and customer; no individual is ranked or blamed.
  - These checks map to the four guardrails every eval covers (hallucinations, private data, unfair treatment, unsafe actions); see `05-evals/human-rubric.md`.
- **Failure behaviour:**
  - The brief is still saved, with "Not verified" at the top and the failing checks listed.
  - If the failure is in the planning tool (draft doesn't match), Juno lists the mismatch and stops editing. It never discards changes to make the numbers match.
  - The final Slack notice says "Draft not verified" and names what failed. Nothing is silently dropped.

## Eval plan

The human eval rubric in `05-evals/human-rubric.md` scores one brief and its change list per sprint, with its pass bar. Over time: the keep rate from the comparison run (share of proposed moves the team keeps), how many changes each plan needs, and how long the planning meeting takes.

## Out of scope

- Saving, publishing or discarding a plan; changing or creating real tickets.
- Messaging anyone but the PM, or posting to channels.
- Placeholders for work that isn't committed or dated on the roadmap.
- Planning across products or teams outside the four pods.
- Deciding anything the ladder doesn't settle, including contested priorities and whether an exec ask counts as a commitment.
