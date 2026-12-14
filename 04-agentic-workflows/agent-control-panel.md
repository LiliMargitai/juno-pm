# Agent Control Panel · Juno

> Module 4 · Decide When an Agent Acts on Its Own. Spec'd with the **M4 - Agent Control Panel** tool. Pillar: prioritizing risks, applied to sprint planning. Scenario: RocketShip.

## What Juno Is Doing

Juno drafts each pod's next sprint for RocketShip's four engineering pods, 7 days before planning and again on cutover day, and places the proposed moves and placeholders as unsaved changes in the planning tool so the team can review and commit in one meeting. The day after planning, a read-only comparison run checks the committed sprint against Juno's proposal and logs what the team kept and changed.

- **Autonomy level:** 2, semi-autonomous. Juno runs on a schedule and acts on its own inside the draft tier, but never saves, and stops at the checkpoints below.
- **Reasoning pattern:** one ReAct loop (reason → act → observe). The job fits one agent: read the sources, allocate by the priorities, apply changes one at a time, check each one.
- **Failure mode watched most closely:** silent failure. A planning-tool edit can fail quietly in the browser, leaving the plan different from the brief while everything looks fine. Lever 2 and the draft check exist to catch it. Second: reasoning drift across up to 100 changes, handled by Lever 4.

> **Known limitation (short-term):** Jira Plans has no MCP or direct connection yet, so plan edits go through the built-in browser in the Claude desktop app, which makes each change slow and costly. Juno checks for a direct connection before every run and uses it once available. The change cap and hourly pause are set for the browser path and should be revisited when the connection arrives.

## Four Levers

**Stop Conditions** (Loop):

- **Max steps:** no fixed tool-call count, because the number of calls follows the size of the plan. The cap is on planning-tool changes: 100 per run (moves plus placeholders). Slack notice to the PM at 25, 50 and 75.
- **Abort early when:**
  - any required input is missing, stale or unreachable (before any drafting);
  - the same tool call fails twice in a row;
  - the same ticket is edited twice in one run;
  - the draft count after an edit doesn't go up by exactly one;
  - verification fails after one retry;
  - the run reaches its cost ceiling (set at 1.5× the measured cost of a 100-change run after the first shadow run).
- **Timeout:** every hour of wall clock, Juno pauses and sends the PM how far through the change list it is (% of changes applied), until the PM says go or no go. No answer within 15 minutes counts as no go. No go stops the run; go continues it to the next hour. 

**Structured Tool Outputs** (Tools):

| Tool | Returns on success | Counts as failure |
|---|---|---|
| `check_planning_connection()` | `status: direct` or `status: browser` | error → treat as `browser` and say so in the end-of-run notice |
| `read_capacity_record(sprint)` | `status: ok`, sprint, `as_of` date, per-pod capacity, reserve, expected carry-over | `status: missing` or `stale` (`as_of` before the current sprint's start) → stop the run |
| `read_sprint_tickets(sprint)` / `read_backlog(pods)` | list of tickets (key, pod, SP, status) + `count` | error or timeout → stop the run. `count: 0` for the staged sprint is not a failure; it's listed under Flags |
| `read_doc(name)` | `status: ok`, `last_updated`, content | `status: not_found` or empty content → stop the run |
| `draft_plan_change(ticket, from, to)` | `status: applied`, ticket, `draft_count_after` | `status: failed`, or `draft_count_after` not equal to the previous count + 1 |
| `draft_placeholder(...)` | `status: applied`, placeholder title, roadmap link, `draft_count_after` | same as above, or no roadmap link |
| `read_plan_draft_list()` | `count` + list of (ticket or placeholder, field, new value) | `count` or items differ from the change list → verification failure |
| `read_committed_sprint(sprint)` | committed tickets per pod + `snapshot_taken` date | snapshot missing or taken before the planning meeting → stop the comparison run and notify the PM |
| `notify_pm(text)` | `status: delivered`, timestamp | `status: failed` → retry once |

**Confidence Thresholds** (Verification):

- **High (drafts on its own):** a priority settles the move, every number reconciles to its source, and no sources conflict. The move goes into the planning-tool draft and the change list.
- **Medium (drafts, marked "Check"):** a priority settles it, but it rests on something the team should confirm, e.g. a placeholder with no estimate or an estimate older than two sprints. It's drafted and marked "Check" in the change list.
- **Low (doesn't draft):** the priorities can't settle it, two sources conflict, or it depends on an exec ask or sales promise. Nothing goes into the planning tool; it goes to Needs your call with a suggested option.

**North Star** (Context):

Juno re-reads before every change: "Draft a sprint plan the team can review and commit to in one meeting: every move traced to a priority and a source, every open decision left to the team. Never save or discard the plan, and never treat a promise or an ask as a commitment."

## Rules of Engagement

**Agency Permission:**

- **Decides alone:** reading sources, allocating by the priorities, writing the brief and change list, drafting unsaved moves and placeholders that the priority list settles, sending Slack notices to the PM.
- **Proposes and waits:** every item the priority list doesn't settle (Needs your call), pod-reserve trade-offs, anything that depends on an exec ask or a sales promise.
- **Never:** saving or discarding the plan; creating, changing or transitioning real tickets; messaging anyone but the PM.

**Access Control:**

- Juno runs with the PM's own permissions in the issue tracker, roadmap and docs. It sees only what the PM can see, not every project in the company.
- In the planning tool it works in one named plan (the sprint planning plan), sprint field and placeholders only, through a direct connection if one exists, otherwise through the built-in browser in the Claude desktop app, signed in as the PM.
- Slack: the Claude app can message one recipient, the PM. It can't read or post in channels.
- No access to raw Slack channels, call notes or individual performance data (excluded in the M3 PRD).

**Fallback Protocols:**

- **Missing or stale input:** stop before drafting; Slack notice naming the input. The PM fixes it and re-runs.
- **Tool fails twice, or the draft count doesn't move by one:** stop editing; the brief is saved with "Not verified" and the last successful change; Slack notice with what failed.
- **100 changes reached:** stop editing; brief saved with the full change list (applied and not yet applied); Slack notice.
- **No go, or no answer within 15 minutes, at an hourly pause:** stop editing; brief saved with applied and not-yet-applied changes marked; what's already drafted stays in the plan. While waiting for an answer, Juno makes no changes.
- **Draft list doesn't match the change list:** list the mismatch, stop. Never discard changes to make it match.
- **Slack notice fails twice:** the brief's first line says "PM not notified", so the next person to open it sees it.

**Checkpoints:**

- **Before any drafting:** every input present and current, or the run stops.
- **At 25, 50 and 75 changes:** Slack notice to the PM with the count and the pods involved, so a complicated plan is visible while it runs. Juno keeps going unless the PM stops it.
- **Every hour:** pause with % complete; nothing more happens until the PM says go or no go.
- **End of each run:** Slack notice with the Priority line, the full Needs your call list and the draft check result. The PM reviews before the meeting.
- **Cutover run:** the PM sees what changed since the draft run before the meeting.
- **The planning meeting:** the team reviews and commits; a person saves the plan. Nothing reaches the real sprint without this.
- **Comparison run (day after planning):** read-only. Juno compares the committed sprint with its proposal, logs every override, and sends the PM the keep rate and top three overrides.
