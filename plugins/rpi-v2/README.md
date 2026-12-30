# RPI Plugin

**R**esearch, **P**lanning, **I**mplementation - context engineering workflow for AI-assisted development.

## Origin and credits

- **rpi is [hoblin](https://github.com/hoblin)'s work**, published in [hoblin/claude-ruby-marketplace](https://github.com/hoblin/claude-ruby-marketplace). `rpi-v2` is a port of rpi 2.1.0, as of commit [`15b4371`](https://github.com/hoblin/claude-ruby-marketplace/tree/15b43715d7260261708ae4a00ca2c31704f8938f/plugins/rpi): the last version with `create_plan`, `iterate_plan`, `implement_plan`, `validate_plan` and `commit`, which rpi 3.0 removed.
- **It goes back to HumanLayer.** In hoblin's words: "This workflow is adapted from HumanLayer's [Advanced Context Engineering for Coding Agents](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents)."
- **License:** MIT, Copyright (c) 2025 hoblin, see [LICENSE](LICENSE), kept as upstream ships it. Thirteen files (four agents, eight skills and `bin/rpi-v2-spec-metadata`) are derived from [HumanLayer](https://github.com/humanlayer/humanlayer)'s `.claude/` and `hack/` files and stay under the Apache License 2.0, Copyright (c) 2024, humanlayer Authors, see [LICENSE-APACHE](LICENSE-APACHE). [NOTICE](NOTICE) lists them.
- **What the port changes:** the plugin is named `rpi-v2`, so its commands and agents (`/rpi-v2:create_plan`, `rpi-v2:codebase-analyzer`, …) never clash with rpi 3.x's `rpi:` ones; and the thoughts system is a plain `./thoughts/` directory in each repository, with no `~/thoughts` repository and no syncing.
- **What Visuality adds:** the `review_code` skill, the flow's last step after `implement_plan`, and the `review_domain_language` skill, an optional conversation that makes sure a plan or a branch has not disturbed the project's domain language. `create_plan`, `iterate_plan` and `implement_plan` choose names by its principle file, and `create_plan` and `review_code` mention it as a possible next step. Everything else is hoblin's 2.1.0 as it was.

## Philosophy

This workflow is adapted from HumanLayer's [Advanced Context Engineering for Coding Agents](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents).

> "The contents of your context window are the **ONLY lever** you have to affect the quality of your output."

LLMs are stateless functions. Each turn is `context window in → next step out`. The problem: research, code exploration, and iteration fill your context with noise. The solution: **Frequent Intentional Compaction** - compress understanding into artifacts, start fresh, reload only what's needed.

A bad line of code is just one bad line. A bad line in a **plan** creates hundreds of bad lines. A misunderstanding in **research** creates thousands. Focus human attention on the highest-leverage artifacts.

**Do not outsource thinking.** The agent researches and drafts - you review and refine. The plan is not ready until *you* say it's ready.

## Installation

```bash
claude plugin install rpi-v2@visuality
```

Then run `/rpi-v2:thoughts_init` to set up the thoughts system. The command will:
1. Check that the current directory is a git repository
2. Create `./thoughts/shared/{handoffs,plans,research,notes}` if missing

It leaves `.gitignore` alone: whether `thoughts/` is committed with the code is the repository's choice.

## The Workflow

The flow has five steps, each a skill you run in its own session:

```
research_codebase → create_plan → iterate_plan → implement_plan → review_code
```

`research_codebase` documents the code as it is today, when the area is new to you; `create_plan` and `iterate_plan` produce the plan you approve; `implement_plan` builds it phase by phase; `review_code` reviews the whole branch against its base, fixes what it finds and commits.

One more step is optional and fits at two points: `review_domain_language`. It makes sure one change has not disturbed the project's domain language: that the names it introduces fit the language the project already speaks, and that each of them reveals its intention.

```
research_codebase → create_plan → [review_domain_language plan] → iterate_plan → implement_plan → review_code → [review_domain_language branch] → implement_plan on the change plan
```

- **On the plan**, before any code: the cheap moment, since a name changes by editing a document. The result is the plan itself, amended with a `Domain and names` section, which `implement_plan` then follows.
- **On the branch**, after `review_code`: it covers the names that were invented during implementation, which no plan shows. The result is a change plan. It never changes code; `implement_plan` runs the change plan in a fresh session.

It is a conversation, not a report, and it starts from the whole picture, never from a single term. The agent opens with one complete proposal: the target structure of the change as a tree of folders and classes, under the names it would give them, beside the project's language, with what each change costs. You look at the whole, steer and decide, and it writes only when you say so. Either document can be reopened later with the same skill.

The conversation deserves a session of its own, and a high reasoning effort pays off there. Carrying out a change plan is mechanical: run it in a fresh session at your usual effort, not in the session that held the conversation.

The key insight: **you will start new sessions frequently**. Each session produces a document (plan, research, handoff) that captures refined understanding. The next session reads that document - no context is "transferred", just loaded fresh.

```
SESSION 1: Create Plan
─────────────────────────────────────────────────────────────
/rpi-v2:create_plan MYX-123
  → Agent spawns research subagents
  → Agent asks questions on key decisions
  → Agent writes plan to thoughts/shared/plans/
  → Context full of research noise
─────────────────────────────────────────────────────────────
                    📄 ARTIFACT: plan file contains refined understanding

/new ─────────────────────────────────────────────────────────

OPTIONAL SESSION: Review Domain Language on the plan (fresh context)
─────────────────────────────────────────────────────────────
/rpi-v2:review_domain_language plan ./thoughts/shared/plans/2026-01-06/MYX-123.md
  → Agent learns the language the project already speaks
  → Agent proposes the whole: a tree of folders and classes
    under the names it would give them
  → You steer from the whole picture
  → You say "amend the plan"; agent renames throughout,
    adds "Domain and names"
─────────────────────────────────────────────────────────────
                    📄 ARTIFACT: plan with decided names and naming rules

/new ─────────────────────────────────────────────────────────

SESSION 2: Iterate Plan (fresh context)
─────────────────────────────────────────────────────────────
(review plan file yourself first)

/rpi-v2:iterate_plan ./thoughts/shared/plans/2026-01-06/MYX-123.md
  - Review ticket, parent task, sibling subtasks
  - Narrow scope to current task only
  → Agent reads plan, updates it
─────────────────────────────────────────────────────────────
                    📄 ARTIFACT: plan updated

/new ─────────────────────────────────────────────────────────

SESSION 3: Iterate Plan again (fresh context)
─────────────────────────────────────────────────────────────
/rpi-v2:iterate_plan ./thoughts/shared/plans/2026-01-06/MYX-123.md
  - Wrong order of phases 5 and 6
  → Agent fixes
─────────────────────────────────────────────────────────────
                    📄 ARTIFACT: plan refined and approved

/new ─────────────────────────────────────────────────────────

SESSION 4: Implement Phase 1 (fresh context)
─────────────────────────────────────────────────────────────
/rpi-v2:implement_plan ./thoughts/shared/plans/2026-01-06/MYX-123.md
  Start phase 1
  → Agent reads plan, implements phase 1
  → Agent updates checkboxes, commits code
─────────────────────────────────────────────────────────────
                    📄 ARTIFACT: plan updated with progress

/new ─────────────────────────────────────────────────────────

SESSION 5: Continue Implementation (fresh context)
─────────────────────────────────────────────────────────────
/rpi-v2:implement_plan ./thoughts/shared/plans/2026-01-06/MYX-123.md
  Phase 1 done, continue with phases 2 and 3
  → Agent reads plan, sees phase 1 ✓, continues
─────────────────────────────────────────────────────────────
                    📄 ARTIFACT: commits on the feature branch

/new ─────────────────────────────────────────────────────────

SESSION 6: Review Code (fresh context)
─────────────────────────────────────────────────────────────
/rpi-v2:review_code main ./thoughts/shared/plans/2026-01-06/MYX-123.md
  → Agent loads the project's standards and review skills
  → Agent reviews every commit since the merge-base with main
  → Agent fixes findings, runs the checks, commits on top
  → Agent reports each finding: fixed, or why not
  → You shape it further; agent follows up in new commits
─────────────────────────────────────────────────────────────

/new ─────────────────────────────────────────────────────────

OPTIONAL SESSION: Review Domain Language on the branch (fresh context)
─────────────────────────────────────────────────────────────
/rpi-v2:review_domain_language branch main ./thoughts/shared/plans/2026-01-06/MYX-123.md
  → Agent reviews the names the branch added, planned or not,
    against the project's language
  → Agent proposes the target structure as a tree, with costs
  → You steer from the whole picture
  → You say "write the plan"; agent writes a change plan
  → No code changes
─────────────────────────────────────────────────────────────
                    📄 ARTIFACT: change plan, with the cost of each rename

/new ─────────────────────────────────────────────────────────

(to reconsider it later)
/rpi-v2:review_domain_language ./thoughts/shared/plans/2026-01-20/MYX-123-domain-language-changes.md

(to carry it out)
/rpi-v2:implement_plan ./thoughts/shared/plans/2026-01-20/MYX-123-domain-language-changes.md
─────────────────────────────────────────────────────────────
```

### Why New Sessions?

- Context fills with noise (search results, failed attempts, exploration)
- Fresh context + artifact = clean start with refined understanding
- Small phases fit in one session; complex phases get their own

## Plugin Contents

```
rpi-v2/
├── agents/                    # Research + review subagents
│   ├── codebase-analyzer.md
│   ├── codebase-pattern-finder.md
│   ├── documentation-researcher.md
│   ├── review-docs.md
│   ├── review-generic.md
│   ├── review-performance.md
│   ├── review-rails.md
│   ├── review-tests-minitest.md
│   ├── review-tests-rspec.md
│   ├── review-ticket-delivery.md
│   ├── thoughts-analyzer.md
│   └── web-search-researcher.md
├── skills/                    # Workflow skills
│   ├── create_plan/SKILL.md
│   ├── iterate_plan/SKILL.md
│   ├── implement_plan/SKILL.md
│   ├── validate_plan/SKILL.md
│   ├── review_code/SKILL.md
│   ├── review_domain_language/
│   │   ├── SKILL.md
│   │   └── references/intention-revealing-names.md
│   ├── research_codebase/SKILL.md
│   ├── create_note/SKILL.md
│   ├── create_handoff/SKILL.md
│   ├── resume_handoff/SKILL.md
│   ├── commit/SKILL.md
│   ├── feature/SKILL.md
│   ├── review-pr/SKILL.md
│   ├── document-code/SKILL.md
│   ├── sessions/SKILL.md
│   ├── thoughts_init/SKILL.md
│   ├── gh-issue/SKILL.md
│   ├── brainstorm/SKILL.md    # Roles in the software factory
│   ├── manager/SKILL.md
│   ├── worker/SKILL.md
│   ├── copilot-assisted-feature-delivery/SKILL.md
│   └── self-reviewed-feature-delivery/SKILL.md
├── bin/                       # Executables, on the agent's PATH
│   ├── session-start … session-close
│   ├── session2md
│   └── rpi-v2-spec-metadata   # Frontmatter metadata for thoughts documents
├── hooks/                     # SessionStart: lists the executables
└── lib/                       # Code the executables share
```

## Thoughts Directory Structure

The plugin writes to a plain `./thoughts/` directory at the root of each repository:

```
./thoughts/
└── shared/
    ├── handoffs/         # Context transfer documents
    ├── plans/            # Implementation plans
    ├── research/         # Codebase research
    └── notes/            # General notes
```

## Research Subagents

These agents are spawned by `/rpi-v2:create_plan` and `/rpi-v2:research_codebase` to gather context:

### Codebase Agents

| Agent | Purpose |
|-------|---------|
| **rpi-v2:codebase-analyzer** | Traces data flow, understands HOW code works |
| **rpi-v2:codebase-pattern-finder** | Finds existing patterns to model new code after |

### External Research Agents

| Agent | Purpose |
|-------|---------|
| **rpi-v2:documentation-researcher** | Fetches library docs via Context7 |
| **rpi-v2:web-search-researcher** | Searches web for modern docs and best practices |

### Thoughts Agents

| Agent | Purpose |
|-------|---------|
| **rpi-v2:thoughts-analyzer** | Discovers and analyzes documents in `thoughts/` directory |

## Review Subagents

These agents are spawned in parallel by `/rpi-v2:review-pr`, which picks the roster for the repo's tech stack. Each carries a static system prompt — the orchestrator hands them artifact paths and parameters, never interpretation:

| Agent | Audits |
|-------|--------|
| **rpi-v2:review-rails** | Rails conventions and architecture |
| **rpi-v2:review-ticket-delivery** | whether the PR delivers the ticket (always runs; carries the security sweep) |
| **rpi-v2:review-performance** | performance and cross-tenant leakage |
| **rpi-v2:review-tests-rspec** | test quality and coverage (RSpec repos) |
| **rpi-v2:review-tests-minitest** | test quality and coverage (minitest repos) |
| **rpi-v2:review-docs** | documentation quality and clarity |
| **rpi-v2:review-generic** | any domain in the diff with no expert reviewer |

## Commands

### Planning

**`/rpi-v2:create_plan`** - Create detailed implementation plans through interactive research

- Spawns research subagents to gather codebase and external context
- Interactive planning process with user feedback
- Creates plans with phases, success criteria, and detailed steps
- Each phase = one atomic commit
- Chooses the names the plan sets by the plugin's naming principle ([`intention-revealing-names.md`](skills/review_domain_language/references/intention-revealing-names.md)) and the project's existing language, since those names carry through the implementation
- Output: `thoughts/shared/plans/YYYY-MM-DD/{ticket}-description.md`

**`/rpi-v2:iterate_plan`** - Update existing plans based on feedback

- Focused, precise updates to existing plans
- Confirms understanding before making changes
- Only researches what's necessary for specific changes
- Chooses the names it sets, when it adds or changes phases, by the same naming principle as `create_plan`

### Implementation

**`/rpi-v2:implement_plan`** - Execute approved plan from `thoughts/shared/plans/`

- Follows plan's intent while adapting to reality
- Implements each phase fully before moving to next
- Chooses the names the plan doesn't list by the same naming principle and the plan's `Domain and names` section
- Updates checkboxes in plan files as work progresses
- Pauses for manual verification after each phase

**`/rpi-v2:validate_plan`** - Verify implementation matches plan (for unsupervised runs)

- Runs automated verification commands
- Documents pass/fail status
- Identifies deviations from plan

**`/rpi-v2:review_code`** - Review a whole branch, fix what it finds, commit (the flow's last step)

- Reviews everything since the merge-base with the base branch (given, or detected), committed work included
- Loads the project's own practices first, wherever they live: `CLAUDE.md` and other agents' rule files, the project's review skills and other skills covering the stack, standards folders and ADRs, linter configs, the plan the branch implements; where nothing is written, the existing code's patterns
- Checks correctness, security and data exposure, the project's conventions, tests, and delivery against the plan; stack-neutral
- Fixes each finding or reports it with a reason; asks only when a fix would change the developer's own decision
- Interactive: after the report, the developer pushes back, picks up reported findings or points at areas, and the review continues
- Runs the project's tests and linters, commits on top without rewriting history, never commits `thoughts/`, pushes nothing
- Notes the clock at step boundaries, inside commands it runs anyway, so a timing breakdown is measured when you ask for one
- Usage: `/rpi-v2:review_code [base-branch] [PR number] [plan-path] [instructions]`

**`/rpi-v2:review_domain_language`** - Make sure a plan or a branch has not disturbed the project's domain language (optional step)

- Scope: one change, a plan or the branch that implements it. Not an audit of the application's domain model: existing names are what the change is measured against
- Learns the language the project already speaks, mostly from the code around the change, and checks every name the change introduces against it: a new word for something the project already names, a project word given a second meaning, an existing name whose meaning the change has shifted, a kind of thing named against the project's pattern
- Judges each name by one principle, intention-revealing names as in Eric Evans's Domain-Driven Design: a line that uses a name says what is going on when read once, without the source or a comment. The principle is in [`skills/review_domain_language/references/intention-revealing-names.md`](skills/review_domain_language/references/intention-revealing-names.md), and `create_plan`, `iterate_plan` and `implement_plan` choose names by it
- Flags by rule: generic words (`Reader`, `Manager`, `Handler`, `Data`, …), words used as both a noun and a verb or for several concepts, names that need a comment, negative names (`not_classified?`, soon used as `!not_classified?`; state `classified?`), and presentation words (`page`, `screen`, `view`, `widget`) in a class that isn't presentation. A new class that can't be named clearly may have more than one responsibility; a word doing many jobs may want a module
- A conversation that starts from the whole picture: it opens with one complete proposal, the target structure as a tree of folders and classes under the names it would give them, with the basics of their API, beside the project's language, and on a branch what each change costs. You say what makes sense, bring your own names and decide. A single name is discussed, with two or three candidates in a line of use, when you pick it out. Plain-text questions
- Writes only when you say so, and only under `thoughts/`: no code changes, no commits
  - `plan`: renames throughout the plan and adds a `Domain and names` section: how the change fits the project's language, the structure as a tree, the name map, and naming rules for the names the plan doesn't list
  - `branch`: a change plan under `thoughts/shared/plans/` for `implement_plan`, always a plan however small: renames and moves only, code-only renames first, migrations and names that other systems or a language model depend on in phases of their own with the cost of verifying them again
- Come back to a saved document in a fresh session: run `plan <plan-path>` again on an amended plan, or pass the change plan's path. It reads what was decided, what was left undecided and what has changed since, and updates the document in place
- Usage: `/rpi-v2:review_domain_language plan <plan-path> [instructions]`, `/rpi-v2:review_domain_language branch [base-branch] [plan-path] [instructions]`, `/rpi-v2:review_domain_language <change-plan-path> [what to reconsider]`

**`/rpi-v2:feature`** - One-shot feature implementation from branch to PR

- Gathers historical context via `rpi-v2:thoughts-analyzer`
- Researches codebase via parallel `rpi-v2:codebase-pattern-finder` and `rpi-v2:codebase-analyzer`
- Implements feature following Rails best practices
- Runs QA checks and creates draft PR
- Self-reviews automatically once CI is green (`/rpi-v2:review-pr` self-review) and marks the PR ready
- For smaller features that don't need multi-session planning

**`/rpi-v2:review-pr`** - Multi-agent PR review with four modes

- **review** (default) — full review, post findings to GitHub
- **re-review** — verify previously requested changes were addressed
- **self-review** — fix findings directly, commit, push, and prepare PR for human review
- **address-feedback** — contextualize reviewer feedback against codebase and design intent, fix accepted concerns, reply to reviewer
- Supports file exclusion/inclusion patterns and custom instructions
- Saves diff to `/tmp/` for context-efficient subagent delegation

### Research & Notes

**`/rpi-v2:research_codebase`** - Document codebase state before planning

- Spawns parallel sub-agents to investigate specific features
- Synthesizes findings into research document
- **ONLY documents, never suggests improvements** (documentarian role)
- Output: `thoughts/shared/research/YYYY-MM-DD/{ticket}-description.md`

**`/rpi-v2:create_note`** - Capture findings as a persistent note

- Captures research findings, subagent outputs, or session context
- Preserves content losslessly without synthesis or transformation
- Lightweight alternative to `research_codebase` for single-source captures
- Output: `thoughts/shared/notes/YYYY-MM-DD/description.md`

### Session Continuity

**`/rpi-v2:create_handoff`** - Compact context for session transfer

- Concise context compaction without losing details
- Captures: tasks, status, learnings, artifacts, next steps
- Includes file:line references for recent changes
- Output: `thoughts/shared/handoffs/{ticket}/YYYY-MM-DD/HH-MM-SS_description.md`

**`/rpi-v2:resume_handoff`** - Resume work from handoff document

- Validates current state against handoff state
- Creates action plan from handoff's next steps
- Handles: clean continuation, diverged codebase, incomplete work, stale handoff

### Utilities

**`/rpi-v2:commit`** - Create git commits with user approval (no Claude attribution)

**`/rpi-v2:document-code`** - The canon for comments and docstrings

- Loads before a comment gets written, not only when documentation is the task
- Rails as the reference: the shape of a contract, where volume belongs, which layer you document
- The delete test, plus the anti-patterns that recur — reasoning narrated in a docstring, restating the line below, shortening when the answer is deletion

**`/rpi-v2:thoughts_init`** - Initialize thoughts system for current repository

- Diagnoses thoughts system state (git repository, `./thoughts/shared/` structure)
- Reports "ready" if everything configured
- Presents fixes needed and executes after authorization

**`/rpi-v2:sessions`** - Read an earlier Claude Code session through `session2md`

### Roles

The skills a software factory runs on: a manager session leads worker sessions, each delivering one feature, with the human deciding what the system should do.

| Skill | For |
|-------|-----|
| **`/rpi-v2:brainstorm`** | Thinking a decision through with the human, and keeping the brainstorm note |
| **`/rpi-v2:manager`** | Turning decisions into tickets, handing them to workers, relaying between workers and the human |
| **`/rpi-v2:worker`** | Delivering one feature as a senior engineer |
| **`/rpi-v2:gh-issue`** | Writing a GitHub issue that hands the human's decisions to the worker who will deliver them |
| **`/rpi-v2:copilot-assisted-feature-delivery`** | Finishing a pull request with Copilot as its reviewer |
| **`/rpi-v2:self-reviewed-feature-delivery`** | Finishing a pull request through blind self-review by reviewer subagents |

## Executables

On the agent's PATH while rpi-v2 is enabled, and runnable by hand. Each prints `--help`, whose first line says what the tool does: a SessionStart hook puts those lines into every session, and back after a compaction, so a new executable is listed on its own.

`session2md` renders a session `.jsonl` as the conversation it was.

`rpi-v2-spec-metadata` prints the date, user and git details that `research_codebase`, `create_note` and `create_handoff` record in a thoughts document's frontmatter.

The rest let a manager session lead worker sessions in tmux: a tmux session per project, named after it, and a window per clone, named after the clone (`one`, `two`). A worker is addressed as `<project>:<clone>`, and runs as `<project>-<clone>`. Every answer says what happened, what happens next and what need not be done.

| Executable | Does |
|------------|------|
| `session-start <project>:<clone> <dir> [claude flags…]` | Finds or creates the window, the agent and a fresh session in `<dir>`; refuses an agent that is working or asking. Starts `claude --permission-mode=bypassPermissions --remote-control <name> -n <name>`; extra flags pass through, e.g. `--resume <session-id>` |
| `session-send <project>:<clone> <text>` | Types into the input box and presses Enter, as the worker's human would; text on stdin works too |
| `session-list [project]` | Each session: working or idle and for how long, model, context size, last ask, latest step |
| `session-peek <project>:<clone>` | The screen now (current action, input box, dialog, status line) and the conversation since the last ask |
| `session-stop <project>:<clone>` | Presses Esc: stops the current turn or closes a dialog; the session keeps its context |
| `session-close <project>:<clone>` | Closes an idle session with `/exit`; the window stays for `session-start` |

## Document Conventions

### Naming Patterns

1. **Ticket-based**: `YYYY-MM-DD/{ticket}-{topic}.md`
   - Example: `2026-01-06/MYX-123-user-authentication.md`

2. **Timestamp-based**: `YYYY-MM-DD/HH-MM-SS_{topic}.md`
   - Example: `2026-01-06/14-30-00_api-flow.md`

### YAML Frontmatter

All documents include metadata:

```yaml
---
date: 2026-01-06 14:30:45 PST
researcher: hoblin
git_commit: abc123...
branch: feature/auth
repository: my-app
---
```
