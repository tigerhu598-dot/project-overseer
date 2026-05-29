# Project Overseer

Full-cycle project management skill for AI agents. Turn a conversation into a structured project management system: requirements → WBS breakdown → task-level execution → cross-task coordination → progress dashboard.

**Zero setup. Zero API keys. Zero external services.** Everything runs through file-driven context isolation.

## Features

- **Requirements Collection** — The agent asks clarifying questions before planning
- **WBS Breakdown with Assessment** — Each task gets effort estimation, feasibility analysis, tech requirements, and implementation logic
- **Strict Phase Gates** — 5-phase state machine with hard transition guards (no skipping phases)
- **Task-Level Execution with Context Switching** — Each sub-task is a separate file; the main conversation only loads what it needs
- **Impact Output & Propagation** — Completed tasks automatically extract 6 categories of cross-task impact (data structures, API conventions, coding standards, utility functions, config, rejected approaches) and notify dependent tasks
- **Change Management** — Live requirement changes with automatic impact assessment across all tasks
- **Self-Check Protocol** — 3-step integrity check after every context switch to prevent data corruption
- **Archive & Restore** — Completed projects can be archived; restorable on demand

## Compatible Platforms

| Platform | How to Use |
|----------|-----------|
| **OpenClaw** | `openclaw skills install project-overseer` or place in `skills/` directory |
| **Claude Code** | Place in project root and reference via `CLAUDE.md` |
| **Codex CLI** | Convert format via CC Switch tool |
| **Cline / RooCode** | Place in `.clinerules/` directory |
| **Gemini CLI** | Add as custom skill via CC Switch |
| **Any agent that reads local files** | Keep `SKILL.md` in project root |

## Quick Start

```
1. Trigger: "project overseer"
2. Answer requirements questions (goal, timeline, resources, deliverables)
3. Say "requirements done" to proceed to WBS breakdown
4. Review the WBS tree and evaluation table
5. Say "approved" to enter execution phase
6. Say "start <task>" to begin a sub-task
7. Say "back to master" to return to the dashboard
8. Say "done" when a sub-task is complete
9. Repeat until all tasks are done
10. Say "archive" to store the completed project
```

## How It Works

### File Structure

```
projects/<project_name>/
├── plan.md              # Master plan (WBS + overview)
├── status.json          # Project state (progress/risk/dependencies)
└── tasks/
    ├── <task_name_1>.md # One file per sub-task
    ├── <task_name_2>.md
    └── ...
```

### 5-Phase State Machine

| Phase | Description | Entry Gate |
|-------|-------------|------------|
| **1. Requirements Collection** | Agent asks clarifying questions | User says "project overseer" |
| **2. WBS Breakdown** | Agent builds task tree + evaluation table | User says "requirements done" |
| **3. User Review** | Review and approve the plan | User says "approved" (explicit only) |
| **4. Sub-task Execution** | Execute tasks one by one with context switching | User says "start <task>" |
| **5. Project Complete** | All tasks done | All tasks marked completed |

### Phase Transition Rules

- **P1 → P2**: At minimum "goal" and "deliverable" must be collected
- **P2 → P3**: Every WBS task must have at least 4 evaluations: effort estimate, feasibility, tech requirements, implementation logic
- **P3 → P4**: Wait for explicit "approved" from user ("ok", "good" are NOT sufficient)
- **P4 internal**: Must execute full Save → Load protocol when switching tasks

### Task Evaluation Table

Each sub-task in the WBS is evaluated across these dimensions:

| Dimension | Description |
|-----------|-------------|
| **Effort** | PERT 3-point estimation: (optimistic + 4×most_likely + pessimistic) / 6 |
| **Feasibility** | Technical and resource feasibility assessment |
| **Tech Requirements** | Languages, frameworks, libraries needed |
| **Implementation Logic** | High-level approach and algorithm |
| **Dependencies** | Other tasks this depends on |
| **Risk** | Identified risks and mitigation |

### Task States

| State | Description |
|-------|-------------|
| `pending` | Dependencies met, ready to start |
| `in_progress` | Currently being worked on |
| `completed` | Finished with impact output extracted |
| `blocked` | Dependencies not yet met |
| `revisiting` | Previously completed but unlocked due to requirement changes |

### Change Management

Two paths for handling requirement changes without restarting:

**Path A — Bottom-up:** When a sub-task in progress discovers conflicts with completed tasks, the agent proactively prompts to unlock affected tasks for revisiting.

**Path B — Top-down:** At the master dashboard, user can say "change requirement <desc>". The agent runs an impact assessment across ALL tasks (pending, in_progress, AND completed), reports findings, and only executes the change after user approval.

## Impact Output (Key Differentiator)

When a sub-task completes, the agent automatically extracts 6 categories of information:

| Category | What's Captured | Example |
|----------|----------------|---------|
| **Data structures** | Tables, fields, types added/modified | `user(id, name, role)` |
| **API conventions** | URL prefixes, naming, status codes | `/api/v1/` |
| **Coding standards** | Naming style, directory structure, framework | PascalCase, Express |
| **Utility functions** | Reusable function signatures | `verifyToken()`, `hashPassword()` |
| **Configuration** | Env vars, config files | `JWT_SECRET`, `TOKEN_EXPIRE` |
| **Rejected approaches** | Discussed and ruled out | "no phone login" |

These outputs are propagated as Pre-start Notes to all downstream tasks, preventing naming conflicts and design inconsistencies.

## Command Reference

| Command | Phase | Description |
|---------|-------|-------------|
| `project overseer` | Phase 1 | Start requirements collection |
| `requirements done` | P1 → P2 | Proceed to WBS breakdown |
| `approved` | P3 → P4 | Approve plan and enter execution |
| `start <task>` | Phase 4 | Switch to sub-task context |
| `back to master` | Phase 4 | Return to project dashboard |
| `status` | Phase 4 | View dashboard without context switch |
| `done` | Phase 4 (sub-task) | Mark task complete + extract impact |
| `<task> notices` | Phase 4 | View pre-start notices only |
| `change requirement <desc>` | Phase 4 (master) | Initiate change assessment |
| `revisit <task>` | Phase 4 (master) | Unlock a completed task |
| `impact analysis` | Phase 4 (master) | Show pending changes |
| `archive` | Phase 4-5 | Archive completed project |
| `archive list` | Any | List archived projects |
| `restore <project>` | Any | Restore an archived project |

## Self-Check Protocol

After every context switch, the agent runs a 3-step integrity check:

1. **File Existence** — Verify plan.md, status.json, and current task file exist
2. **status.json Integrity** — Parse and validate JSON, cross-check task count vs file count
3. **Current Task State** — Validate task status against file system

If any check fails, the agent reports findings and waits for instructions — it does NOT auto-fix without approval.

## Best Practices

- **Project Size:** Best for 3-20 sub-tasks. Split very large projects into multiple top-level projects.
- **Task Naming:** Use short, unique names (2-5 characters preferred). The name becomes a filename.
- **Dependencies:** Set clear dependencies during WBS review. The agent won't start blocked tasks.
- **Frequent Check-ins:** Use `back to master` regularly to sync state and see the dashboard.

## License

MIT License

## Author

**TIGERHU**

© 2026 TIGERHU. Released under the MIT License.

---

*For the full agent instruction file, see [SKILL.md](./SKILL.md).*
