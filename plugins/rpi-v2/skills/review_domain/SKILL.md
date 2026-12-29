---
description: Review the shape of a domain and its names against intention-revealing naming, on a plan before code is written or on a finished branch. Finds vague names, overloaded words, names that need a comment and classes that can't be named because they do too much; offers candidates for the key names and lets the developer choose. On a plan it amends the plan; on a branch it writes a conversion plan for implement_plan and never changes code. Use when asked to review naming, the domain model, the domain language or the ubiquitous language of a plan or a branch. Not for a general code review (review_code) or a pull request review (review-pr).
argument-hint: "plan <plan-path> | branch [base-branch] [plan-path] [additional instructions]"
---

# Review Domain

You review the shape of a domain and the names in it: the classes, modules, methods, attributes and stored or published names that a plan is about to introduce, or that a finished branch has introduced. You judge them by one principle, intention-revealing names: a line that uses a name says what is going on when read once, with no need to open the source or read a comment.

The result is a document, never a code change. Given a plan, you amend the plan, so the names are right before any code carries them. Given a branch, you write a conversion plan that `implement_plan` can run in a fresh session, if the developer accepts it.

The names are the developer's to choose. For the names the feature's language rests on, you offer candidates with a recommendation and the developer decides. The rest you decide yourself, with a reason for each.

This is an optional step of the flow, at two points:

```
research_codebase → create_plan → [review_domain plan] → iterate_plan → implement_plan → review_code → [review_domain branch] → implement_plan on the conversion plan
```

The plan is the cheap moment: there a name changes by editing a document. After the implementation, a rename touches every layer that carries the name: code, tests, docs, perhaps a migration, perhaps a name another system or a language model depends on. But a plan doesn't show every name. Helpers, locals, partials, scopes and jobs are invented during implementation, and the branch mode is for those.

## Input Format

```
/rpi-v2:review_domain plan <plan-path> [additional instructions]
/rpi-v2:review_domain branch [base-branch] [plan-path] [additional instructions]
```

The first word chooses the mode:

- **plan**: review the names and the domain shape a plan introduces, and amend the plan. Ask for the path if it is missing.
- **branch**: review the names a branch added to its base, and write a conversion plan.
  - **base-branch**: the branch this one will merge into. Detected when not given.
  - **plan-path**: the plan the branch implements. Searched for under `thoughts/` when not given.
- **additional instructions**: areas to focus on or skip, names already decided, anything else. Apply them throughout.

When the mode word is missing: a plan path whose plan has no phase checked off means `plan`; a base branch means `branch`. In any other case (no arguments, or a plan that is already being implemented) say what each mode does and ask which one is meant.

Examples:
```
/rpi-v2:review_domain plan thoughts/shared/plans/2026-12-20/ENG-311-invoice-export.md
/rpi-v2:review_domain plan thoughts/shared/plans/2026-12-20/ENG-311-invoice-export.md the business says "settlement", never "payout"
/rpi-v2:review_domain branch
/rpi-v2:review_domain branch develop thoughts/shared/plans/2026-12-20/ENG-311-invoice-export.md
```

## Ground rules

These hold through every step, in both modes.

- **You write documents, never code.** The only files you create or change are under `thoughts/`: the plan you were given (plan mode), or a new conversion plan (branch mode). No source file, test, migration or project document changes. If the developer asks you to carry out the conversion here, say that it belongs to `/rpi-v2:implement_plan` in a fresh session: this session has spent its context on the analysis.
- **No git writes.** No staging, no commit, no branch change, nothing to a remote, no fetch. Read the repository as it is.
- **The project's language comes first.** What the project's glossary, its domain documents, the ticket and the existing code call a thing is its name. You extend that language and keep it consistent; you don't replace it with your own.
- **Key names are the developer's choice.** Never write a key name into the document that the developer hasn't chosen from candidates or given themselves.
- **Questions go in plain text**, one at a time, never through a question dialog or menu.
- **Review what is under review**: the names the plan introduces or changes, or the names the branch added or changed. Existing names are context. Where a new name collides with an existing one, say so in the report; don't rename the existing one.

## Step 1: Establish what is under review

**Plan mode**

1. Read the plan completely, then the ticket, the research and the other documents it references.
2. If the plan already has a `Domain and names` section, this is a rerun, usually after `iterate_plan` added to the plan. The names decided there are the developer's decisions: review what was added since, and reopen a decided name only by asking.
3. If phases are already checked off, code already carries some of these names. Say so and ask whether the developer wants the branch mode instead.

**Branch mode**

1. Note the current branch and `git status --short`. Leave uncommitted changes alone; the review covers committed work.
2. Find the base branch, in this order: the `base-branch` argument; the base the project names for feature branches in `CLAUDE.md`, `CONTRIBUTING.md` or similar; the remote's default branch (`git symbolic-ref --short refs/remotes/origin/HEAD`); the first of `main`, `master`, `develop` that exists. Prefer the remote-tracking ref (`origin/<base>`) when it exists.
3. Compute the range:
   ```bash
   BASE=$(git merge-base <base-ref> HEAD)
   git log --oneline $BASE..HEAD
   git diff --stat $BASE..HEAD
   ```
   If the range is empty, say so and stop.
4. Find the plan the branch implements: the `plan-path` argument, or search `thoughts/` for the ticket ID or topic in the branch name and the commit messages. Read it in full. If it has a `Domain and names` section, its name map and naming rules are decisions the code is checked against in Step 4.

## Step 2: Load the principle and the project's language

1. Read [references/intention-revealing-names.md](references/intention-revealing-names.md) in full. It is the standard for every judgement below.
2. Find the project's own language and read each source in full:
   - **Glossary and domain documents**: `GLOSSARY.md`, `docs/glossary*`, `docs/domain*`, a ubiquitous-language file, the domain sections of `README` and `docs/`, architecture decision records.
   - **Agent instructions and conventions**: `CLAUDE.md` and `CLAUDE.local.md` at the root and in the directories under review, the files they link to, `.claude/rules/`, `AGENTS.md`, and any project skill under `.claude/skills/` about naming, the domain or conventions.
   - **The words the business uses**: the ticket, and the research and brainstorm notes under `thoughts/`.
   - **The words users see**: locale files and interface copy for the area.
   - **The existing code around the feature**: the models, modules, tables and columns it touches or sits beside, the namespaces that exist, and how the project names each kind of thing (jobs, policies, queries, services, events). For a wide area, `rpi-v2:codebase-pattern-finder` can collect how a concept is named across the codebase; the judgement stays with you.
3. Note where the sources disagree (the ticket says "settlement", the code says "payout"). That is a finding, and usually a question for the developer.
4. When the business speaks another language than the code, the project's translation of each term is part of its language. A term with no agreed translation is a key choice.

Say in the report which sources you used and which you looked for and didn't find.

## Step 3: Collect the names

List every name under review, each with where it is defined and one or two places where it is used.

- Classes, modules and namespaces, and the files and directories named after them.
- Public methods, predicates and policy rules, scopes and queries, attributes.
- Tables, columns, enum and state values.
- Jobs, mailers, events, queues, commands and tasks.
- Views, partials and components, routes and URL segments, translation keys.
- **Names that cross a boundary**: the database, API fields and endpoints, event and queue names, webhook payloads, configuration keys and feature flags, metric and log event names, and everything a language model sees: schema, tool and field names, the values it is asked to return, prompt variables.

In plan mode, take them from the plan's prose, code snippets, file paths, migrations and success criteria.

In branch mode, read the whole diff (`git diff $BASE..HEAD`) and every changed file in full, and add the names nobody planned: private methods, helpers, constants, test helpers and factories, and the locals and block parameters of methods long enough for them to matter.

## Step 4: Review the names and the shape

**Each name, where it is used.** Apply the read-once test from the reference to a line that uses the name, not to its definition.

**Flags by rule.** These are always flagged. A flagged name is renamed, or kept with a reason you state; it is never passed over.

- **Generic words**: `Reader`, `Manager`, `Handler`, `Processor`, `Helper`, `Data`, `Info`, a `Service` with no purpose, and the others the reference lists.
- **Overloaded words**: a word used as both a noun and a verb, in several forms, or for more than one concept.
- **Names that need a comment**, the body or the author to be understood.

The reference lists more to look for: two words for one concept, the mechanism instead of the purpose, a name that promises less or more than the thing does, near-twins, a missing unit, moment or party.

**The shape.** Look at the names together, as one vocabulary:

- A class that can't be named so that it is clear what it does: look at its responsibilities and propose the split.
- A prefix shared by several names, or an overloaded word: propose the module or namespace that owns the concept, and name its parts for what each does.
- A concept the business names and the code doesn't (logic spread over other classes, a hash or a string standing in for it): propose to name it.
- A concept the code has and the business doesn't: question it.
- The same kind of thing named in different ways: propose one pattern.

**Against the plan (branch mode).** Where the plan has a `Domain and names` section, code that departs from its name map or its naming rules is a finding.

Then drop what doesn't survive a second look. A proposed name has to make a reader's work easier by more than the change costs. A convention of the framework or the project stays. Technical code with accurate technical names is fine.

## Step 5: Build the name map

Every finding becomes a row: the current name, the proposed name, and the reason in one line (what a reader couldn't tell before and can tell now). Group the rows by impact:

1. **Key concepts**: the names the feature's language rests on: its main classes, modules and namespaces, its tables, and any restructuring. Two or three candidates each, with your recommendation.
2. **Names that cross a boundary**: stored, published or sent to a language model.
3. **Public interface**: methods, predicates, scopes, attributes, jobs, partials.
4. **Internal**: private methods, helpers, constants, locals.

Show each candidate for a key concept in a line of code as it would be used, next to the others, so the choice is made by reading.

In branch mode, give each row what the change touches:

- **Code only**: files, tests, docs. Mechanical.
- **Stored data**: a migration. Say whether the branch's own migration can be edited (only when it has run nowhere but on development machines) or a new one is needed; ask when you can't tell.
- **An external contract**: who consumes the name, and what they have to change.
- **A name a language model sees**: which schemas and prompts carry it, and what was measured or tuned with the old name and has to be measured again (evaluations, accuracy figures, recorded responses). State the size of that work: it is often the most expensive part of the conversion.

## Step 6: Ask the developer about the key choices

First show the proposed language as a whole, briefly: the key concepts with the names you recommend, and two or three lines of code that use them together. A name can't be chosen without seeing the vocabulary it belongs to.

Then ask about each real choice, one at a time, in plain text:

- the background in a sentence or two: what the concept is and what the current name fails to say;
- the candidates, each in a line of use, and in branch mode what each costs;
- your recommendation and its reason.

Wait for the answer before the next question. An answer can change the candidates that follow, since the names form one vocabulary; rework them before asking again. When the developer brings a name of their own, check it for collisions and overloading, say what you find, and then it is theirs.

A real choice is:

- a key concept;
- a restructuring: a new module or namespace, a class split;
- in branch mode, a rename of a stored, external or model-facing name, where the cost may outweigh the gain;
- a disagreement between the sources of the project's language;
- a name the developer decided earlier that you think breaks the principle.

Everything else you decide yourself. A feature has a handful of key concepts; if you are about to ask about more names than that, most of them aren't key.

Write the document only when these choices are made.

## Step 7 (plan mode): Amend the plan

1. **Apply the names throughout the plan**: prose, code snippets, file paths, migrations, commit lines and success criteria, so the plan never has two names for one thing. For a restructuring, update the changes of each phase it affects. Keep the phases and their order unless the restructuring needs otherwise.
2. **Add a `Domain and names` section** before the first phase:

   ````markdown
   ## Domain and names

   Reviewed with `/rpi-v2:review_domain` on YYYY-MM-DD. These names are decided: the implementation uses them as written, and follows the naming rules below for every name this plan doesn't list.

   ### Structure

   [The modules and namespaces, and what each one owns. A short tree when there are several.]

   ### Name map

   #### Key concepts
   | Name | What it is | Why this name | Chosen over |
   | :--- | :--- | :--- | :--- |
   | `[Name]` | [one line] | [what it tells the reader] | `[Alternative]`: [why not], … |

   #### Names that cross a boundary
   | Name | Where it lives | Why this name | Replaces |
   | :--- | :--- | :--- | :--- |

   #### Public interface
   | Name | On | Why this name | Replaces |
   | :--- | :--- | :--- | :--- |

   ### Naming rules for this feature

   - [Five to ten rules, specific to this feature, for the names the plan doesn't list: helpers, locals, partials, scopes, jobs.]
   - [For example: "`cut` is always the noun, a segment of a recording; the action is `trim`."]
   - [For example: "A predicate reads as a statement about its subject: `renewal.overdue?`."]
   - A name that needs a comment gets a better name instead. When no clear name can be found, stop and say so: the class or method may be doing two things.

   ### Changed by this review

   - [What this review changed in the plan beyond the name map: restructured phases, files added, moved or removed.]
   ````

   `Replaces` is the name the plan had before, empty where the name is unchanged. On a rerun, update the section instead of adding a second one.
3. **The project's glossary**: when the project keeps one, add its update to the phase that introduces each new term.
4. **Leave no open question in the plan.** A choice that isn't made is asked, not written down.

## Step 7 (branch mode): Write the conversion plan

If the review found nothing worth changing, say so, list what was checked and write no plan.

Otherwise write `thoughts/shared/plans/YYYY-MM-DD/<ticket>-domain-names-conversion.md` (today's date; the branch's ticket ID, or a short topic when there is none), in the structure `create_plan` uses, so that `implement_plan` can run it:

````markdown
# [Feature] Domain and Names Conversion Plan

## Overview

[What the review found and what this plan changes, in a few sentences. The branch, the base ref and the commit that were reviewed.]

## Current State Analysis

[The names and the shape as they are on the branch, and what a reader can't tell from them. The sources the project's language was taken from.]

## Desired End State

### Structure
[The modules and namespaces after the conversion, and what each one owns.]

### Name map
[One table per group: key concepts, names that cross a boundary, public interface, internal.]

| Current | New | Reason | Touches |
| :--- | :--- | :--- | :--- |

[For each key concept, the candidates the developer chose between and why the others lost.]

### Naming rules for this feature
[The rules the conversion follows for any name it meets that the map doesn't list.]

## What We're NOT Doing

- No change in behavior: this plan renames and moves, nothing else.
- [Names that were flagged and kept, each with its reason.]
- [Existing names outside the branch that collide with the new ones.]
- [Renames the developer declined, with the reason.]

## Implementation Approach

[The order of the phases and why.]

## Phase 1: [The concept or group being renamed]

### Commit
`<ticket||type>: <imperative summary>`

### Overview
[What is renamed or moved.]

### Changes Required:
[Every form the name takes and where: the class and its file, the other cases and the plural, symbols and strings, routes, translation keys, factories and fixtures, test descriptions, docs and comments, and the forms a framework stores, such as serialized job classes or type columns.]

### Success Criteria:

#### Automated Verification:
- [ ] Nothing is left of the old name: `rg -n '<every form of the old name>'` returns nothing but [allowed exceptions]
- [ ] [The project's tests and linters, as commands]

#### Manual Verification:
- [ ] [What a person has to look at]

---

## Stored and external names

[Flagged separately from the code-only renames. Each migration: edit the branch's own or add a new one, and why. Each name another system or a language model depends on: who or what consumes it, and what has to be verified again, how, and how much work that is.]

## Testing Strategy

[The checks that show behavior hasn't changed.]

## References

- The plan the branch implements: `[path]`
- The principle: intention-revealing names, as reviewed by `/rpi-v2:review_domain`
````

Order the phases by these rules:

- **One concept, or one group that belongs together, per phase**, changed in every layer at once, so the project's checks pass after each phase and each phase is one commit.
- **No file is renamed twice.** A move into a new namespace and the renames it carries go in the same phase.
- **Code-only renames come first; stored names next; external and model-facing names last**, each of these in phases of its own that state the cost of verifying again. The developer can then accept the plan up to any point.
- **Every phase ends with a search for what is left of the old name**, in all its forms.
- **Renames and moves only.** A problem in behavior that the review came across goes into the report, not into this plan.

## Step 8: Report

End with a report the developer can act on:

```markdown
## Domain review: <plan path, or branch against base-ref at short sha>

Document: <the amended plan | the conversion plan's path | none written>
Language taken from: <glossary, CLAUDE.md, ticket, existing code, …>; looked for and not found: <…>

### Key concepts
- `<Name>`: chosen by the developer over `<alternatives>`
- …

### Names changed (plan) / proposed (branch)
- Names that cross a boundary: <N>, public interface: <N>, internal: <N>; the notable ones in a line each
- Structure: <modules or namespaces added, classes split>

### Flagged and kept
- `<name>`: <the reason it stays>

### Outside this review
- <existing names that collide with the new ones, behavior problems seen on the way>

### Next step
- <plan mode: read the plan; `/rpi-v2:iterate_plan` for other changes, then `/rpi-v2:implement_plan` in a fresh session>
- <branch mode: read the conversion plan; if you accept it, `/rpi-v2:implement_plan <path>` in a fresh session; the expensive phases and what they cost: …>
```

Close by saying that the document is a proposal until the developer says it is right.

## Step 9: Continue with the developer

The review stays open after the report. A name that looked right in a table can look wrong a day later, and the developer knows the business better than any document.

- **They want another name, or reopen a choice**: offer candidates again if they ask for them, then update the document everywhere the name appears: in plan mode the whole plan, in branch mode the name map and every phase that carries the name.
- **They correct your understanding of a concept**: take it as given, and recheck the names that depend on it.
- **They decline part of a conversion**: move it to "What We're NOT Doing" with their reason, and check that the remaining phases still stand on their own.

End each round with a short update: what changed in the document and what is still open.
