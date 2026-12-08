---
name: to-tasks
description: Break a plan, spec, or PRD into independently-grabbable tasks using tracer-bullet vertical slices, one document per slice. Use when user wants to convert a plan into tasks, create implementation tickets, or break down work into tasks.
disable-model-invocation: true
---

# To Tasks

Break a plan into independently-grabbable tasks using vertical slices (tracer bullets).

## Process

### 1. Gather context

Use the project's domain glossary vocabulary in `CONTEXT.md` all the time.

Respect ADRs (in docs/adr) in the area you're touching.

### 2. Draft vertical slices

Break the plan into **tracer bullet** tasks.

<vertical-slice-rules>

- Before forming other tasks, look for opportunities to prefactor the code to make the implementation easier.
- Each slice cuts a narrow but COMPLETE path through every layer (schema, API, UI, tests) — vertical, NOT a horizontal slice of one layer
- A completed slice is demoable or verifiable on its own

</vertical-slice-rules>

### 4. Present for review

Show the proposed breakdown as a numbered list, in **dependency order** (blockers first). For each task, show:

- **Title**: short descriptive name
- **What it delivers**: the end-to-end behaviour this task makes work

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Should any tickets be merged or split further?

Iterate until the user approves the breakdown.

### 5. Publish tasks

For each approved task, write a task doc in the `tasks` folder in `docs` path of the project.

Publish in **dependency order**.

<task-template>

**What to build:** the end-to-end behaviour this ticket makes work, from the user's perspective — not a layer-by-layer implementation list.


- [ ] Acceptance criterion 1
- [ ] Acceptance criterion 2

</task-template>

Avoid specific file paths or code snippets. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it and note briefly that it came from a prototype. Trim to the decision-rich parts — not a working demo, just the important bits.
