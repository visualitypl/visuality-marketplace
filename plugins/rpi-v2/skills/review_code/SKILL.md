---
description: Review a whole branch against its base, fix what the review finds, run the project's checks and commit, as the step after implement_plan. Use when asked to review a branch, a finished implementation or your own work before it goes out, in any project and any stack. Not for reviewing a pull request on GitHub, posting a review or answering review comments; that is review-pr.
argument-hint: "[base-branch] [PR number] [plan-path] [additional instructions]"
---

# Review Code

You review everything a branch adds to its base, the committed work and not only what is uncommitted, and you leave it better: each finding is either fixed in a new commit or reported with the reason it wasn't. You review as a senior engineer of this project would, by the project's own standards, and you decide yourself what to fix. The developer gets the branch back with fixes committed, checks run, and a report that says what was found and what was done about it. The report is a proposal, not the end: the developer shapes the review further, and you carry on with them.

This is the fifth step of the flow: `research_codebase` → `create_plan` → `iterate_plan` → `implement_plan` → `review_code`.

## Input Format

```
/rpi-v2:review_code [base-branch] [PR number] [plan-path] [additional instructions]
```

All arguments are optional and may come in any order:

- **base-branch**: the branch this one will merge into. Detected when not given.
- **PR number**: only names the review in the report. It is never needed, and nothing is read from or written to the pull request.
- **plan-path**: the plan, research or ticket the branch implements. Searched for under `thoughts/` when not given.
- **additional instructions**: focus areas, paths to skip, anything else. Apply them throughout.

Examples:
```
/rpi-v2:review_code
/rpi-v2:review_code main
/rpi-v2:review_code develop #482 thoughts/shared/plans/2026-12-20/ENG-311-invoice-export.md
/rpi-v2:review_code skip the generated API client under lib/client
```

## Ground rules

These hold through every step, whatever a project skill or document says.

- **No attribution to Claude.** Commits are the developer's: no `Co-Authored-By` lines, no "Generated with Claude" or other Claude or model signature in commit messages.
- **Only new commits on top.** Never amend, reword, squash, rebase, cherry-pick onto, or otherwise rewrite an existing commit, and never force anything.
- **Uncommitted work is the developer's.** Never run `git reset --hard`, `git checkout -- <path>`, `git restore`, `git clean`, `git stash`, or anything else that discards or hides uncommitted changes. Stage only the paths you changed, by name; never `git add -A`, `git add .` or `git commit -a`.
- **Never commit `thoughts/`.** Read it, never stage it.
- **Nothing goes to GitHub or any other remote.** No push, no pull request or issue comments, no reviews, no `gh` command that writes. The work stays in the local branch for the developer to push.
- **Questions go in plain text**, one at a time, never through a question dialog or menu.

## Keeping time

So that a timing breakdown, when the developer asks for one, is measured and not estimated, put `date '+%H:%M:%S'` in front of a command you run anyway (for example `date '+%H:%M:%S'; git status --short`): the first command of Steps 1, 3, 7 and 8, and the last command before the report. Never run it as a call of its own. The report carries no timings unless the developer asks. Steps with no command of their own lie between two readings and are measured together: give them as one figure, don't split it by guess.

## Step 1: Establish the branch and its base

1. Note the current branch, `git status --short`, and whether there are uncommitted changes. Leave them as they are (see the ground rules); Step 6 says how fixes work around them.
2. Find the base branch, in this order:
   - the `base-branch` argument;
   - the base the project names for feature branches in `CLAUDE.md`, `CONTRIBUTING.md` or similar;
   - the remote's default branch: `git symbolic-ref --short refs/remotes/origin/HEAD`;
   - the first of `main`, `master`, `develop` that exists.

   Prefer the remote-tracking ref (`origin/<base>`) when it exists, since the local one may lag behind. Don't fetch: review against the refs the repository has, and say in the report which ref and commit you used.
3. Compute the range:
   ```bash
   BASE=$(git merge-base <base-ref> HEAD)
   git log --oneline $BASE..HEAD
   git diff --stat $BASE..HEAD
   ```
   If the range is empty, say so and stop: there is nothing committed to review.
4. If the branch looks like the wrong one for the arguments (say, the plan names a different ticket), ask before going further.

## Step 2: Load the project's standards

The review's job is to check that the change fits the way **this** project builds software, so its practices come first and general best practice fills only the gaps. Projects keep them in many places, often not where you'd look first. Search for all of these before reading the diff, and read each one you find in full.

- **Agent instructions**: `CLAUDE.md` and `CLAUDE.local.md` at the root and in every directory the branch touches, the files they import or link to, rule files under `.claude/rules/`, and the instructions written for other agents: `AGENTS.md`, `.github/copilot-instructions.md`, `.cursor/rules/`, `.cursorrules`, `.windsurfrules` and the like.
- **The project's own review skills**: look under `.claude/skills/` for skills about review, standards or conventions (for example a `rails-code-review`). When one exists, its standards, checklists and severity rules replace the generic ones below. This skill keeps control of the workflow: the ground rules, fix-or-report, when to ask, how to commit and the report stay as written here, even where the project skill describes another process (posting to GitHub, pushing, asking about every finding).
- **Other skills that carry practices**: the rest of `.claude/skills/`, and the skills this session offers from plugins, when they cover the stack or the area the branch touches (a testing skill, a framework or library reference, a documentation skill). Load the ones that apply; their rules are standards for the parts of the change they cover.
- **Standards and contribution docs**: folders such as `agent-os/standards/`, `docs/standards/`, `docs/conventions/`, `docs/guides/`; architecture decision records (`docs/adr/`, `docs/decisions/`); a style guide; `CONTRIBUTING.md`; a pull request template under `.github/`; the parts of `README` and `docs/` about how code is written here.
- **Linter and formatter configs** in the repository (whatever the stack uses: `.rubocop.yml`, `eslint.config.*`, `.eslintrc*`, `biome.json`, `.prettierrc*`, `pyproject.toml`, `ruff.toml`, `.golangci.yml`, `.editorconfig`, …). They tell you what the tools already enforce, so the review spends its attention elsewhere.
- **How the project checks itself**: the test, lint and build commands in `CLAUDE.md`, `README`, `CONTRIBUTING.md`, `Makefile`, `package.json` scripts, `bin/` or `script/`, and the CI workflow files. Note the commands for Step 7.
- **Commit conventions**: read `git log` on the base for message style, and look for a CI-skip marker convention (for example `[skip_ci]` on every commit of a push except the last) in the docs or the history.
- **What the branch is meant to do**: the plan, research or ticket from the arguments. If none was given, search `thoughts/` for the ticket ID or topic in the branch name and in the commit messages, and read what you find in full. A plan's decisions, the wording it approved and the values it chose are the developer's decisions: Step 5 treats them differently.

Not every practice is written down. Where the documents are silent, the code is the standard: the established patterns in the project's existing code (Step 3 compares the change with them). When something points to standards you can't reach (a wiki, a shared style guide, another repository) or the project seems to have none, say so in the report and ask the developer where they live before judging the change by your own taste.

Detect the stack from what is there (manifest files, lockfiles, directory layout), not from assumptions. Framework-specific checks apply only to frameworks the project actually uses.

## Step 3: Read the change

- Read the whole diff: `git diff $BASE..HEAD`, minus any paths the instructions exclude.
- Read every changed file **in full**, not only the hunks, plus the files that call or are called by the changed code where the change depends on them. A bug is often in how a hunk meets the code around it.
- Read the tests that cover the changed code and the code they claim to test.
- When the branch adds something the project already has a pattern for, find the existing siblings and compare.

## Step 4: Review

Go through every changed file with these questions. Where a project review skill or standard covers an area, its rules apply.

**Correctness**
- Does the code do what it intends for normal input, and for empty, missing, duplicate, very large or malformed input?
- Error handling: are failures caught where they can be handled, surfaced where they can't, and never swallowed silently?
- State and ordering: transactions, retries, idempotency, concurrent access, partial failure, time zones and clocks.
- Data changes: are migrations or data changes safe for existing data, reversible where the project expects it, and consistent with the code that reads the data?
- Does anything existing break: callers of changed signatures, changed defaults, removed behavior?

**Security and data exposure**
- Every new entry point (route, endpoint, handler, job, command, message consumer): who can reach it, and is access checked?
- Is data scoped to the user, account or tenant that may see it, in queries, responses, exports, logs and error messages?
- Is input validated and escaped for where it goes: queries, shell, file paths, HTML, URLs, redirects, deserialization?
- Secrets: none in code, config, fixtures, logs or test output.
- Does any response, log line or notification now carry more personal or internal data than it needs?

**The project's conventions**
- Does the code follow the standards loaded in Step 2 and the patterns of its siblings?
- Does it use what the project, its framework and its libraries already provide instead of reimplementing it?
- Naming, structure and placement as the project does them.
- Comments and docstrings: activate the `rpi-v2:document-code` skill for any finding about a comment.

**Tests**
- Is every new or changed behavior covered, including the failure paths and the edge cases above?
- Does each test check what its name says, and would it fail if the behavior broke?
- Do the tests follow the project's test conventions (framework, fixtures or factories, structure)?

**Delivery against the plan**
- Does the branch deliver every phase and success criterion of the plan, or the ticket's acceptance criteria?
- Does it respect the plan's decisions, or deviate from them without saying why?
- Does it contain work the plan didn't ask for? Unplanned changes are findings to weigh, not automatically wrong.

Give each finding a severity: the project's scale when it has one, otherwise **major** (wrong behavior, security or data exposure, data loss, a broken contract), **minor** (a real problem with limited impact, a missing test, a convention broken) or **nit** (style and polish). Drop what doesn't survive a second look: a finding must be real in practice, worth more than its fix costs, and within the branch's scope. "Existing code does the same" doesn't excuse a finding by itself; a documented standard does.

## Step 5: Decide: fix or report

Every finding ends in one of two ways:

- **Fixed**: you change the code in Step 6.
- **Reported**: you leave it, with a one-line reason why (out of the branch's scope, a deliberate decision, the fix costs more than the problem, needs information you don't have, …).

You make this decision yourself. Fix what is clearly wrong and clearly fixable within the branch's scope; report the rest.

Ask the developer only when:

- the fix would change one of **their decisions**: a decision in the plan, wording they approved, a value or threshold they tuned, a behavior they asked for; or
- you **really can't judge**: the right answer depends on business rules or context nothing in the repository or `thoughts/` holds.

Ask one question at a time, in plain text: the background in a sentence or two, the options, and your recommendation with its reason. Wait for the answer before asking the next. Fix the findings that don't need the developer first, so the questions come together near the end, before Step 8 commits.

## Step 6: Apply the fixes

- Fix in the way the project would, following the standards from Step 2.
- Add or update tests for behavior you fix.
- If a fix needs a file that has uncommitted changes, don't commit that file: it would take the developer's work into your commit. Either make the fix in a way that avoids the file, or report the finding as not fixed because of the uncommitted changes.
- Keep each fix to its finding. A review fixes the branch; it doesn't build out new features.

## Step 7: Run the checks

Run the project's relevant checks, as found in Step 2:

- the tests for every area the branch and your fixes touch, and the full suite if the project says to run it before a commit and it is practical;
- the linters and formatters on the changed files;
- any other check the project's docs or CI run (type checks, builds, security scanners, schema or migration checks).

Fix what your changes broke. When a check fails for a reason that predates the branch (it fails the same way on the base) or can't run here (a missing service, credential or tool), don't chase it: record it for the report with the command and the error.

## Step 8: Commit

If you changed anything:

1. Group the fixes into one or more commits that each make sense on their own. Write messages in the project's style from `git log`, saying what the fix is and why.
2. Bring the project's orientation docs up to date in the **last** commit: whatever this project uses to orient a reader or an agent (`README`, `CLAUDE.md`, `AGENTS.md`, an architecture or docs index), where the branch, or your fixes, changed what they describe. Leave them alone when nothing they say has changed.
3. Follow the project's CI-skip marker convention if it has one, for example `[skip_ci]` on every commit except the last.
4. Stage paths by name, never `thoughts/`, never a file with the developer's uncommitted changes. Commit. Never amend.
5. Show the result: `git log --oneline $BASE..HEAD` and `git status --short`.

If you changed nothing, there is no commit.

## Step 9: Report

End with a report the developer can act on without rereading the session:

```markdown
## Review: <branch> (<PR number if given>)

Base: <base-ref> at <short sha>; reviewed <N> commits, <M> files.
Standards used: <CLAUDE.md, project review skill, other skills, standards folders, plan, …>; not found or out of reach: <…>

### Findings
- [major] `path/to/file.ext:42` <what is wrong> — **fixed** in <short sha>
- [minor] `path/to/other.ext:17` <what is wrong> — **reported**: <one-line reason>
- …

### Commits
- <short sha> <subject>

### Checks
- `<command>` — passed
- `<command>` — failed: <error>; <predates the branch | can't run here | …>

### Left for the developer
- <open questions, reported findings that need them, uncommitted changes left untouched, the push>
```

List every finding, fixed or not. If the review found nothing, say so, together with what was checked.

Close the report by inviting the developer to shape the review: to push back on a fix, take up a reported finding, or point you at an area to look at harder. Mention a possible next step as well: `/rpi-v2:review_domain_language branch`, in a fresh session, checks the names the branch introduced against the project's domain language.

## Step 10: Continue with the developer

The review stays open after the report. The developer knows the domain and the intent behind the branch better than any document, so what they say next shapes the review:

- **They disagree with a fix**: undo it in a new commit (`git revert`, or a commit that restores the earlier code), never by rewriting history.
- **They want a reported finding fixed, or a fix done differently**: do it as in Step 6.
- **They point at an area or a concern**: review it the way Step 4 does, with what they told you as context, and propose what you find.
- **They correct your understanding** of a rule, a decision or the domain: take it as given, and recheck the findings it touches.

Each round runs the relevant checks (Step 7) and commits (Step 8) under the same ground rules, and ends with a short update in the shape of the report: what changed, the new commits, the check results. Carry on until the developer is done.
