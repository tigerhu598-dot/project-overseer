# Project Overseer — Complete Product Manual

> Turn your AI assistant into a real project manager.
> Author: TIGERHU · MIT License

---

## 1. One-Liner

**Project Overseer** is a project management framework for AI assistants. It turns a single conversation into a structured project management system: **Requirements Collection → Search References → WBS Breakdown → Task-by-Task Execution → Impact Sync → Progress Dashboard**.

Everything runs through the file system — zero configuration, zero API keys, zero external services.

---

## 2. Why Use It

If you build projects with AI, you've likely run into these problems:

| Pain Point | Project Overseer's Solution |
|------------|---------------------------|
| AI forgets after chatting, context gets lost when it's too long | Each subtask gets its own file; only load what's needed when switching tasks |
| Work on the front, forget the back — design conflicts across tasks | Completed tasks automatically extract key info and pass it to dependent tasks |
| Midway requirement changes waste all prior work | Changes automatically assessed for impact; only redo affected parts |
| All progress tracked through mental notes | State machine + dashboard, progress at a glance |
| AI writes code with inconsistent style | 148 coding standard templates — set the rules before starting |

**Bottom line**: Save yourself the effort of manually syncing info, chasing progress, and aligning style.

---

## 3. Quick Start (Everything You Need to Know)

### Example Conversation for a Complete Project

```
You: Project Overseer
AI: Let's plan the project. First, what's the project about?
You: Build a blog site — user registration, login, posting articles, comments. Team of 3, deliver in 2 weeks.
...
(AI finishes asking requirements, conversations continue)

You: Requirements done
AI: Want me to search GitHub for reference projects?
You: No need, go ahead and plan

AI: (Reads TypeScript + Next.js templates, generates project-standards.md)
     Coding standards generated. Please open the file to confirm.
You: Standards confirmed
AI: (Breaks down tasks, estimates effort)
     Here's the WBS breakdown and evaluation table. Please review.

     | Task                 | Effort | Feasibility | Dependencies |
     |----------------------|--------|-------------|-------------|
     | 1.1 Database Design  | 3h     | High        | -           |
     | 1.2 User Registration| 4h     | High        | 1.1         |
     | 1.3 User Login       | 3h     | High        | 1.1         |
     | 2.1 Article CRUD     | 8h     | Medium      | 1.1         |
     | 2.2 Comments         | 5h     | Medium      | 2.1         |
     | 3.1 Frontend Pages   | 10h    | High        | All         |

You: Approved

(AI creates task files)

You: Start Database Design
AI: Let's discuss the details of database design.
...
(Discussion complete)
You: Done
AI: Database Design marked complete. Extracting impact output: user table schema, article table schema…
     This info has been passed to dependent tasks (User Registration, User Login, Article CRUD) as pre-start notes.

You: Start User Registration
AI: Pre-start notes for this task:
     Database design is complete with the following table schema…
...
(Repeat until all tasks are done)

You: Status
AI: Showing dashboard — 3/6 complete, currently executing: Article CRUD
...

You: Archive
AI: Project archived. Relevant experience saved for future reuse.
```

---

## 4. Feature Modules

### 4.1 5-Phase State Machine

Projects go through 5 phases, **no skipping allowed**:

```
P1 Requirements → P1.5 GitHub Search (optional) → P2 WBS Breakdown → P3 User Review → P4 Execution → P5 Complete
  ↑                    ↑                             ↑                 ↑              ↑             ↑
You start         You decide search            You confirm        You approve    You execute    All done
```

Each phase has a clear "gate" — conditions must be met to proceed, nothing moves forward blindly.

### 4.2 WBS Breakdown + Evaluation Table

AI breaks the project into subtasks, each annotated with 7 pieces of info:

> **Effort** (optimistic/most likely/pessimistic) → **Feasibility** → **Tech Requirements** → **Implementation Logic** → **Dependencies** → **Risks**

The evaluation table is written to `plan.md` for you to review.

### 4.3 Impact Propagation Mechanism (Core Differentiator)

This is what sets Project Overseer apart from other task lists.

**When subtask A completes, AI automatically extracts 8 categories of key info:**

| Extraction          | Example                                    |
|---------------------|--------------------------------------------|
| Data structures     | user table(id, name, email, password_hash) |
| API contracts       | POST /api/v1/auth/register                 |
| Coding conventions  | Naming style used in current project       |
| File changes        | src/models/user.js created                 |
| Dependency config   | bcrypt@5.1, JWT_SECRET                     |
| Key decisions       | Using JWT, not session                    |
| Utility functions   | verifyToken(token) signature               |
| Risk boundaries     | Third-party API has no retry               |

**This info is automatically propagated to downstream tasks:**

```
Task A completes → extract info → pass to tasks dependent on A → B sees "Pre-start Notes" automatically
```

**Result**: When working on later tasks, earlier decisions are automatically remembered — no manual digging required.

### 4.4 Change Management

Need to change requirements mid-execution? Don't start over.

```
You: Add a requirement — add an admin panel
     ↓
AI scans all tasks — which are unaffected, which need tweaks, which completed ones need unlocking and redo
     ↓
Generates an impact analysis report for you to review
     ↓
You confirm → AI updates the plan, unlocks affected tasks, notifies dependent tasks
     ↓
You only redo the affected parts
```

Two trigger methods:
- **You proactively say**: "Add requirement: ..."
- **Conflict discovered during subtask execution**: AI proactively asks "A previous task's approach conflicts with this one. Want to unlock and redo?"

### 4.5 Coding Standards Template System

Before starting work, AI detects your tech stack and automatically generates a coding standards file (`project-standards.md`).

**Template inventory (16 files / 148 rules):**

```
Language templates (pick one):
  TypeScript/JavaScript · Python · Go · Rust

Project type templates (layered on top):
  React (29 rules) · Next.js (21 rules) · Express (20 rules) · FastAPI (20 rules)
  Django (19 rules) · Go Web (19 rules) · Rust Backend (20 rules)

Common templates (always layered):
  AI Behavior Rules · Anti-Pattern Checklist · Testing Conventions · Git Conventions · Logging Conventions
```

Effect: **Set the rules before starting — AI writes code with consistent style.**

### 4.6 Other Features at a Glance

| Feature              | What It Means                                             |
|----------------------|-----------------------------------------------------------|
| **Time Tracking**    | Records actual time spent per task for better future estimates |
| **Cross-Project Memory** | Key decisions from completed projects are auto-archived for reuse in similar future projects |
| **Feature Toggles**  | Don't like a feature? Toggle it off in one config file    |
| **Integrity Self-Check** | Each task switch automatically checks files for corruption — stops and alerts you if found |
| **Archive & Restore** | Pack completed projects away; restore anytime you need   |

---

## 5. Command Reference

### Phase Control

| You Say                           | What It Does                                        |
|-----------------------------------|----------------------------------------------------|
| **Project Overseer**              | Start a new project                                |
| **Requirements done**             | Requirements collection complete, proceed to next step |
| **Search** / **No need to search** | Whether to search GitHub for reference projects    |
| **Integrate requirements**        | Integrate search results into the plan             |
| **Standards confirmed**           | Coding standards reviewed and confirmed             |
| **Approved**                      | Approve WBS plan, enter execution phase            |

### Execution

| You Say                     | What It Does                                 |
|-----------------------------|----------------------------------------------|
| **Start \<task name\>**     | Begin working on a specific subtask          |
| **Back to master**          | Save progress, return to dashboard            |
| **Done**                    | Mark current task as complete                |
| **Status**                  | View dashboard (without exiting current task) |

### Change & Maintenance

| You Say                                        | What It Does                     |
|------------------------------------------------|----------------------------------|
| **Add requirement: …**                        | Initiate a requirements change   |
| **Unlock \<task name\>**                      | Manually redo a completed task   |
| **Impact analysis**                           | See what the current change affects |
| **Time tracking**                             | View time spent per task         |
| **Archive** / **Archive list** / **Restore \<project\>** | Archive completed projects |

---

## 6. Appendix (Reference Only)

### A. Technical Specifications

```
Project file structure:
projects/<project_name>/
├── plan.md                    # Master plan (WBS + evaluation table + change history)
├── status.json                # Project state (task status + time tracking + dependencies)
├── project-standards.md       # Coding standards (template-generated)
└── tasks/
    ├── TaskA.md               # Discussion log + impact output
    └── TaskB.md

Task states: pending → in_progress → completed / blocked / revisiting
revisiting = completed but unlocked for redo due to requirement changes
```

### B. Agent Discipline (AI Must Follow)

1. **Write before switching** — save current progress to file before loading a new task
2. **Integrity check** — verify file exists, is readable, and format is correct after loading
3. **User-driven pace** — never start any task without a command
4. **No phase skipping** — every gate must be explicitly passed
5. **No auto-fix** — report corruption and wait for user instructions
6. Coding details follow the 11 rules in **ai-specific.md**

### C. Quick Install

#### Required files

Copy **all of the following** to your project or agent config directory — the `templates/` folder is essential for the coding standards system:

```
SKILL.md              # Agent instruction file (the skill itself)
templates/            # Template folder — 15 files (148 rules), required for project-standards generation
├── typescript-javascript.md
├── python.md
├── go.md
├── rust.md
├── react-frontend.md
├── nextjs-fullstack.md
├── express-backend.md
├── fastapi-backend.md
├── django-backend.md
├── go-web-service.md
├── rust-backend.md
├── ai-specific.md
├── anti-patterns.md
├── testing-conventions.md
├── git-conventions.md
└── logging-observability.md
```

#### Platform installation

| Platform     | How To                                                                                          |
|-------------|------------------------------------------------------------------------------------------------|
| **OpenClaw**  | `openclaw skills install project-overseer` or place the `project-overseer/` folder (with `SKILL.md` + `templates/`) into your `skills/` directory |
| **Claude Code** | Place `SKILL.md` + `templates/` in project root, reference via `CLAUDE.md`                     |
| **Codex CLI** | Convert format via the CC Switch tool, then reference                                           |
| **Cline / RooCode** | Place `SKILL.md` + `templates/` in `.clinerules/` directory                               |
| **Gemini CLI** | Add as a custom skill via the CC Switch tool                                                   |
| **Any agent that reads local files** | Keep `SKILL.md` + `templates/` in project root                                           |
