# Juno PM, by Lili Margitai

> Juno drafts RocketShip's next sprint for all four engineering pods a week before planning, explains every move by the rule behind it, and leaves every decision and the final save to the team.

_Lili Margitai · AI Product Management Certification, Nov 14, 2026 weekend cohort · Dec 2026_

This repo is my final project for the **AI Product Management Certification**. Each module's artifact lives in its own folder.

**What Juno does.** Every sprint, RocketShip rebuilds its plan from scratch while deadlines, pod limits and promises made outside product sit in different places. Juno reads the capacity record, roadmap, strategy, capacity note and sales pipeline, allocates work by a fixed decision ladder (carry-over, dated commitments, reserve, strategy priority, roadmap order), and places only the proposed moves as unsaved changes in the planning tool. It sends the PM a Slack notice through the Claude app with the brief and every decision the team needs to make. The day after planning, it compares the committed sprint with its draft to track how much the team kept. It never saves the plan, never changes a ticket, and stops the moment an input is missing.

**Known limitation (short-term).** Jira Plans has no MCP or direct connection yet, so Juno edits the plan through the built-in browser in the Claude desktop app, which greatly slows each run and raises its cost. Juno checks for a direct connection before every run and switches to it as soon as it's released, which is expected soon.

---

## Module artifacts

### M1 · Save a Prompt as a Reusable Skill
- **Skill file**, [`01-prompting/skill-file.md`](01-prompting/skill-file.md). Role, task, decision ladder, constraints and output format for the sprint draft planner.

### M2 · Prototype the Idea Worth Building
- **Prototype**, [`02-prototype/prototype.md`](02-prototype/prototype.md). The one-screen sprint brief with sample RocketShip data, what it tests, and evidence from a live planning-tool test.

### M3 · Write an AI PRD Engineers Can Build from
- **AI PRD**, [`03-harness-prd/prd.md`](03-harness-prd/prd.md). All six harness surfaces: required sources, tools and deliberate omissions, run limits, memory and archive, permissions, verification.

### M4 · Decide When an Agent Acts on Its Own
- **Agent Control Panel**, [`04-agentic-workflows/agent-control-panel.md`](04-agentic-workflows/agent-control-panel.md). Level 2 autonomy: a 100-change cap, an hourly go / no-go pause, structured tool outputs, and checkpoints ending at the planning meeting.

### M5 · Write the Rubric That Scores AI Output
- **Human eval rubric**, [`05-evals/human-rubric.md`](05-evals/human-rubric.md). The four guardrails checked on every eval (hallucinations, private data, unfair treatment, unsafe actions), three quality dimensions, calibration and a pass bar.

### M6 · Prove the AI Feature Is Worth Keeping
- **Final presentation**, `final-presentation.html`. Built in the **Final Project Deliverables Builder** from the files above, then committed here.

---

## Repo structure

```
juno-pm/
├── README.md                          ← this overview
├── final-presentation.html            ← M6: final presentation, from the builder
├── 01-prompting/
│   └── skill-file.md                  ← M1: Juno's skill file (Role/Task/Constraints/Format)
├── 02-prototype/
│   └── prototype.md                   ← M2: prototype link + debrief
├── 03-harness-prd/
│   └── prd.md                         ← M3: AI PRD specifying all six harness surfaces
├── 04-agentic-workflows/
│   └── agent-control-panel.md         ← M4: Agent Control Panel
└── 05-evals/
    └── human-rubric.md                ← M5 lab: human eval rubric
```

---

_Certification submission, AI Product Management Certification._
