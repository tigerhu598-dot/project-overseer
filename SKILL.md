---
name: 项目总管 (Project Overseer)
author: TIGERHU
description: "Full-cycle project management skill. Collect requirements, break down into WBS, assign tasks with effort estimation/feasibility/tech requirements/implementation logic, execute via file-driven virtual sub-sessions, coordinate cross-task impacts, and provide a master dashboard. Triggers: 项目总管, project overseer."
---

# 项目总管 (Project Overseer)

Manage projects from fuzzy requirements to completed tasks. Pure natural language interaction, file-driven architecture.

**Core idea**: Instead of platform sub-sessions, use files for context isolation. Each sub-task gets its own file; the main conversation only loads what it needs.

---

## Directory Structure

```
projects/<project_name>/
├── plan.md              # Master plan (WBS + overview)
├── status.json          # Project state (progress/risk/dependencies)
└── tasks/
    ├── <task_name_1>.md # One file per sub-task
    ├── <task_name_2>.md
    └── ...
```

### Agent Discipline Rules
1. **Always write before switching context** — save current progress, then load target files. Never rely on conversation memory alone.
2. **Always verify file integrity** after loading — exists, readable, format correct.
3. **Missing/corrupted file** → report to user, list available files, wait for instruction.
4. **Every discussion round in a sub-task session must be written back** to the task file before leaving.
5. **Directory creation fallback**: If the agent cannot create the `projects/` directory or task files (missing filesystem write permission), output the exact manual commands for the user to run:
   ```
   mkdir -p projects/<project_name>/tasks
   ```
   Then resume the workflow once the user confirms directories exist.

---

## State Machine (Phases are sequential, no skipping)

```
[Phase 1: Requirements Collection]
    │  Entry: user invokes 项目总管 or "project overseer" or similar trigger
    │  Output: write collected info to plan.md
    ▼
[Phase 2: WBS Breakdown]
    │  Gate: user confirms "requirements done" / "需求完毕"
    │  Output: write WBS tree + evaluation table to plan.md; init status.json
    ▼
[Phase 3: User Review]
    │  Gate: user must explicitly say "审核通过" or "approved"
    │  Note: "ok", "good", "没问题" are NOT sufficient — must be explicit
    ▼
[Phase 4: Sub-task Execution]
    │  Gate: all task files created + user says "开工 <task>" / "start <task>"
    │  Loop: start task → discuss → back to master → impact sync → next task
    │  Change Mgmt: at master level, user can add/change requirements at any time
    │              → impact assessment → approval → plan update → unlock affected tasks
    ▼
[Phase 5: Project Complete]
    │  Condition: all tasks marked ✅ completed
    │  Post-completion: user can `archive` to move project to _archived/`
```

### Phase Transition Guards
- **P1→P2**: At minimum "goal" and "deliverable" must be collected; otherwise keep asking.
- **P2→P3**: Every WBS task must have at least 4 evaluations: effort estimate, feasibility, tech requirements, implementation logic.
- **P3→P4**: Wait for explicit "审核通过" or "approved" from the user.
- **P4 internal switch**: Must execute full Save→Load protocol (see below).

---

## File Format Specifications

### plan.md

```markdown
# Project: <name>

## Basic Info
- Goal:
- Time constraint:
- Resources:
- Deliverables:
- Known risks:

## WBS
<tree structure>

## Task Evaluation Table
| Task | Effort (opt/most/pess) | Expected | Feasibility | Tech Requirements | Implementation Logic | Dependencies | Risk |
|------|------------------------|----------|-------------|-------------------|--------------------|-------------|------|

## Current Phase
Phase <n>: <name>

## Revision History
| Date | Change Summary |
|------|----------------|
| YYYY-MM-DD | Initial plan |
| YYYY-MM-DD | Added requirement: <desc> - affected tasks updated |
```

### status.json

```json
{
  "project": "project name",
  "phase": 4,
  "tasks": [
    {
      "id": "1.1",
      "name": "User Module",
      "status": "completed",
      "file": "tasks/User Module.md",
      "dependencies": [],
      "has_impact_output": true
    }
  ],
  "current_task": null,
  "updated_at": "2026-05-28T18:00:00+08:00"
}
```

**Allowed status values**: `pending` | `in_progress` | `completed` | `blocked` | `revisiting`

**revisiting**: A task that was completed but has been unlocked due to requirement changes. It behaves like `pending` (can be started), but with discussion log preserved.

### Task File Format

Every `tasks/<task_name>.md` must contain these sections. No omissions allowed.

```markdown
# Task: <name>

## Basics
- Project:
- Dependencies:
- Expected effort:
- Feasibility:
- Tech requirements:
- Implementation logic:

## ⚠️ Pre-start Notes (auto-populated from completed tasks)
<empty initially>

## Discussion Log
<append each discussion round with "### YYYY-MM-DD HH:MM" timestamp>

## ⚠️ Impact Output (populated on completion)
<empty initially>
_If marked "⚠️ Deprecated", this output is outdated due to requirement changes._
_New impact output replaces deprecated one when task is re-completed._

## Revision History
| Rev | Date | Change Reason | Completing Agent |
|-----|------|---------------|-----------------|
| 1 | YYYY-MM-DD | Initial completion | - |
| 2 | YYYY-MM-DD | <change reason e.g. "new field added, requirement change"> | - |
```

---

## Save/Load Protocol (Mandatory)

### Switching to sub-task (`开工 <task>` / `start <task>`)

```
STEP 1: Validate current state
  ├─ Read status.json
  ├─ If target task is "completed" → reject, reply "task already done. Use '解锁 <task>' or make a requirement change to unlock it"
  ├─ If target task is "in_progress" → warn user about overwrite
  ├─ If target is "revisiting" → proceed (load file; existing discussion log will show context)
  └─ If target is "pending" or "blocked" → proceed

STEP 2: Load target task file
  ├─ Read tasks/<task>.md
  ├─ File not found → report error, list available tasks
  └─ File found → load into active context

STEP 3: Update status.json
  ├─ task.status = "in_progress"
  ├─ current_task = "<task name>"
  └─ updated_at = now

STEP 4: Show task overview
  ├─ Display basics + pre-start notes
  └─ "Now discussing <task> in detail."
```

### Returning to master (`回主项目` / `back to master`)

```
STEP 1: Verify current context is a sub-task
  ├─ If current_task is null → reply "already on master"

STEP 2: Save sub-task progress
  ├─ Append current discussion to tasks/<task>.md Discussion Log
  ├─ Each entry prefixed with "### YYYY-MM-DD HH:MM"
  └─ Verify file is readable after write

STEP 3: Check completion status
  ├─ If user said "完成" / "done" / "完工" in current session:
  │   ├─ status.json: task.status = "completed"
  │   ├─ Execute Impact Extraction (see below)
  │   └─ Execute Notice Propagation (see below)
  ├─ If user only said "back" without marking done:
  │   └─ status.json: task.status = "in_progress" (keep as-is)
  └─ Update status.json updated_at

STEP 4: Load master context
  ├─ Read plan.md
  ├─ Read status.json
  ├─ Read Impact Output sections from all completed tasks (in dependency order)
  └─ Render master dashboard
```

### Self-Check Protocol (Execute After Every Context Switch)

After every `回主项目` or `开工 <task>` operation, run this 3-step integrity check before continuing:

```
STEP 1: File Existence Check
  ├─ plan.md exists?         → YES / NO
  ├─ status.json exists?     → YES / NO
  ├─ current_task file exists? (if current_task is not null) → YES / NO
  └─ If any NO → report exact missing file, list what exists, stop and wait for instruction

STEP 2: status.json Integrity Check
  ├─ Parse status.json. If parse fails → report corruption, show raw content, ask for recovery
  ├─ Cross-check: status.json lists N tasks. tasks/ directory has M .md files.
  │   └─ If N != M → warn user: "status.json has N tasks but tasks/ has M files. Possible inconsistency."
  └─ Validate all status values are in allowed set (pending/in_progress/completed/blocked/revisiting)
      If invalid value found → report and fix to "pending"

STEP 3: Current Task State Check
  ├─ If current_task != null:
  │   ├─ Verify the task's file exists
  │   └─ Verify the task's status is "in_progress"
  └─ If current_task == null:
      └─ Verify no task has status "in_progress" (if found, ask user to resolve)

If all checks pass → "Integrity check passed. Continuing."
If any check fails → report findings, DO NOT auto-fix without user approval.
```

---

### Condition
Extraction runs **automatically** when a sub-task is marked `completed`.

### Extraction Scope
Save these 6 categories from the completed task's discussion:

| Category | What to capture | Example |
|----------|----------------|---------|
| Data structures | Tables, fields, types added/modified | `user(id, name, role)` |
| API conventions | URL prefixes, naming, status codes | `/api/v1/` |
| Coding standards | Naming style, directory structure, framework | PascalCase, Express |
| Utility functions | Reusable function signatures | `verifyToken()`, `hashPassword()` |
| Configuration | Env vars, config files | `JWT_SECRET`, `TOKEN_EXPIRE` |
| Rejected approaches | Discussed and ruled out | "no phone login" |

### Output Format
Write to the `Impact Output` section of the task file:

```markdown
## ⚠️ Impact Output
Type: data structure
Content: user table user(id, username, password_hash, role, created_at)
Affects: all tasks using user_id foreign key

Type: API convention
Content: API prefix /api/v1/users
Affects: product module, order module
---
```

### Notice Propagation

After extraction, scan all `pending` / `blocked` tasks:

```
FOR EACH pending/blocked task:
    IF task.dependencies includes the just-completed task.id:
        ├─ Convert impact output to pre-start notices
        └─ Append to that task's "Pre-start Notes" section
    ELSE IF impact is clearly relevant (shared schema/API/framework):
        ├─ Append anyway
        └─ Rule: better to over-notify than miss
```

---

## Change Management (Live Requirement Changes)

Phase 4 allows two paths for handling requirement changes without restarting the project.

### Path A: Bottom-up (Sub-task Discovery Triggers)

When a sub-task in progress makes a discovery that affects already completed tasks:

```
User starts task B → discovers Task A's approach needs updating
             ↓
Agent proactively prompts:
"The approach we're taking in Task B conflicts with Task A's current
implementation (shared table structure / API prefix / etc).
Shall I unlock Task A for revisiting?"
             ↓
User: "yes" / "unlock A"
             ↓
Agent:
  ├─ status.json: Task A.status = "revisiting"
  ├─ Task A's old Impact Output marked "⚠️ Deprecated - pending re-evaluation"
  ├─ All tasks depending on A get their Pre-start Notes updated with warning
  └─ "Task A is now unlocked. Say '开工 A' to revisit it when ready."
```

### Path B: Top-down (Master Level Requirements Change)

At any time in the master dashboard, GOD can initiate a requirement change:

```
In master dashboard:
User: "加需求 <描述>" / "change requirement <desc>"
             ↓
Agent: Impact Assessment
  ├─ Scan ALL tasks (pending, in_progress, AND completed)
  ├─ For each task, evaluate:
  │   ├─ Does the new requirement affect this task's scope?
  │   ├─ Does it change dependencies?
  │   └─ Does it change the evaluation (effort/feasibility/tech/logic)?
  └─ Summarize findings
             ↓
Agent reports to GOD:
"新需求影响分析：
  ├─ 任务A：[不受影响]
  ├─ 任务B：[需调整 - 添加新字段] → 工时重估
  ├─ 任务C：[新增] → 评估表已生成
  ├─ [已完成]任务D：[受影响] → 需解锁重做
  └─ [已完成]任务E：[不受影响]

是否确认变更？"
             ↓
User: "确认" / "approve"
             ↓
Agent executes the change:
  ├─ Update plan.md (WBS + evaluation table)
  ├─ Create new task files if needed
  ├─ Affected completed tasks → status = "revisiting"
  │   ├─ Old Impact Output marked "⚠️ Deprecated - pending re-evaluation"
  │   └─ Old discussion log preserved in file
  ├─ All dependent tasks get Pre-start Notes updated
  ├─ New tasks added to status.json
  └─ "变更完成！当前进度 X/Y（Y 包含新任务和需解锁重做的任务）"
```

### What Happens to Unlocked Tasks

When a completed task is unlocked to `revisiting`:

1. **Discussion log preserved** — all previous decisions remain in the file for reference
2. **Old Impact Output deprecated** — marked `⚠️ Deprecated`, not deleted
3. **Pre-start Notes updated** — new notices explain what changed and why
4. **Dependencies re-evaluated** — tasks blocked on this one get updated
5. **Re-do is incremental** — only discuss what changed, not the whole task from scratch

### Re-completing a Revisited Task

When GOD finishes revisiting a task and says "done":

```
STEP 1: Re-run Impact Extraction
  ├─ Old Impact Output is replaced (not appended)
  ├─ New notices propagate to dependent tasks
  └─ status.json: task.status = "completed"

STEP 2: If this task was a dependency for blocked tasks:
  └─ Check if any blocked tasks are now unblocked
```

---

## Archive Command

When a project is complete (all tasks done, no revisiting tasks), the user can archive it.

### Behavior (`archive <project>` / `归档`)

```
Agent:
  ├─ Verify all tasks are "completed" (no revisiting, no pending, no in_progress)
  │   └─ If not → refuse: "Project has <N> unfinished tasks. Cannot archive."
  ├─ Verify current context is master (not inside a sub-task)
  │   └─ If in sub-task → refuse: "Please go back to master first."
  ├─ Create archive: rename project directory or create archive manifest
  │   ├─ Move: projects/<name>/ → projects/_archived/<name>-<date>/
  │   └─ If move not possible → "Manual archive needed. Move the project folder manually."
  └─ "Project '<name>' archived. All files preserved in projects/_archived/<name>-<date>/"
```

### Archived projects are:
- Read-only (agent will not modify archived files)
- Still viewable: `归档列表` / `archive list` shows all archived projects
- Restorable: `恢复 <项目名>` / `restore <project>` moves it back to `projects/`

## Master Dashboard Format

On every `回主项目` / `back to master`, render the dashboard in this exact format:

```
📋 Project: <name>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📌 Progress: <completed>/<total> tasks (<percent>%)

 1. <icon> <task>   [<status text>]  → <note>
 2. ...
 ...

⚠️ New notices since last check:
   - <content>

💡 Suggested next: <auto-recommended>
```

### Status Icons
- `✅` — completed
- `🔧` — in_progress
- `🔄` — revisiting (was completed, now unlocked for rework)
- `⏳` — pending (dependencies met)
- `🚫` — blocked (dependencies not met)
- `⚠️` — blocked + high risk

### Status Text
- completed → "Done"
- in_progress → "In progress"
- revisiting → "Rework needed"
- pending → "Ready"
- blocked → "Blocked by: <dependency>"

### Note Rules
- completed + has_impact_output=true → "Impact output available"
- in_progress → "Current task"
- revisiting → "⚠️ Old impact output deprecated"
- pending & blocked → "Depends on <task>"
- High risk → "⚠️ High risk, prepare early"

### Next Step Recommendation
```
IF any revisiting tasks exist:
    ⚠️ Flag: "Some completed tasks need rework due to requirement changes.
         Consider starting with <task>"
ELIF any blocked task became unblocked:
    Suggest starting that task
ELIF any pending tasks exist:
    Suggest the one with fewest dependencies and lowest risk
ELIF all completed (0 revisiting, 0 pending, 0 in_progress):
    Suggest wrapping up the project
```

---

## Error Handling

| Scenario | Response |
|----------|----------|
| **File not found** | Report exact path, list available files in project |
| **status.json missing** | Report to user, list tasks from plan.md, ask for recovery instruction |
| **Phase skip attempt** | Intercept: "Currently Phase X, need to complete <step> first" |
| **Task name not in WBS** | "Task <name> not found in WBS. Available: <list>" |
| **File empty/corrupted** | Report + show error snippet, ask for instruction |
| **Session recovery** (interrupted) | Read status.json current_task, ask user if they want to continue |
| **Start task before approval** | Reject: "WBS not approved yet. Say 审核通过/approved first" |
| **Change requirement without impact assessment** | Require assessment first: run impact of change, present findings, get approval before modifying plan |
| **Unlock a non-existent task** | "Task <name> not in project. Available: <list>" |
| **Re-complete revisiting task** | Normal completion flow; old impact output is replaced, dependent tasks get updated notices |

---

## User Commands Reference

| Command | Allowed Phase | Behavior |
|---------|---------------|----------|
| 项目总管 / 帮我规划 / project overseer | Phase 1 | Start requirements collection |
| 需求完毕 / 需求确认 / requirements done | P1→2 | Proceed to WBS breakdown |
| 审核通过 / 批准 / approved | P3→4 | Create task files, init status |
| 开工 \<任务名\> / start \<task\> | Phase 4 | Switch to sub-task (also works for revisiting tasks) |
| 回主项目 / back to master / back | Phase 4 | Return to dashboard (Save/Load protocol) |
| 状态 / status | Phase 4 | Show dashboard only, no context switch |
| 完成了 / done / 完工 | Phase 4 (sub-task) | Mark complete + impact extraction + propagation |
| \<task\> 注意事项 / \<task\> notices | Phase 4 | Show pre-start notes only, no context switch |
| 加需求 \<描述\> / change requirement \<desc\> | Phase 4 (master) | Initiate change: impact assessment → approval → plan update |
| 解锁 \<任务名\> / revisit \<task\> | Phase 4 (master) | Manually unlock a completed task to revisiting status |
| 影响分析 / impact analysis | Phase 4 (master) | Show current pending changes without executing them |
| 归档 / archive | Phase 4-5 (master) | Archive completed project (moves to projects/_archived/) |
| 归档列表 / archive list | Any | List all archived projects |
| 恢复 \<项目名\> / restore \<project\> | Any | Restore an archived project back to active projects/ |

---

## Working Principles
- **Pure text interaction**, zero script dependency
- **File persistence** — no progress lost on disconnect
- **Minimal context**

---

© 2026 TIGERHU. Released under the MIT License. — only load what's needed for the current focus
- **User drives the pace** — never start a task without explicit command
- **Agent discipline** — follow every protocol step; no improvisation allowed

## Integration with Other Skills
- **GitHub skill** — Publish WBS as Milestones/Issues
- **Notion skill** — Sync task table to Notion database
- **Calendar skill** — Create calendar events from schedule
- **Code skill** — Tech validation within sub-tasks
