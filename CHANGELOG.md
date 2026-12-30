# Changelog

All notable changes to the `visuality-marketplace`.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## Versioning policy

The marketplace version is a rollup of its plugins: the marketplace bumps to the **highest magnitude** of any plugin change released under that marketplace version.

| Change inside a plugin | Marketplace bump |
| :--- | :--- |
| Any plugin patch release (`1.2.3` → `1.2.4`) | patch |
| Any plugin minor release (`1.2.x` → `1.3.0`) | minor |
| Any plugin major release (`1.x` → `2.0.0`) | major |
| Adding a new plugin | minor |
| Removing a plugin, or a structural change that breaks `/plugin marketplace add` | major |

Consumers pin the marketplace tag (`v<marketplace-version>`), which pins every plugin to the exact set shipped at that tag. Each release entry below lists which plugins moved and to what.

## [1.5.1] — 2026-12-30

### rpi-v2: 1.3.0 → 1.3.1 (patch)

#### Removed
- `review_code` no longer keeps time: the "Keeping time" section, which put `date` in front of commands at step boundaries, is gone, and so is its line in the README. It served a one-off measurement; no other skill keeps time, and it isn't `review_code`'s place.

## [1.5.0] — 2026-12-30

### rpi-v2: 1.2.0 → 1.3.0 (minor)

Changes from the first real runs of `review_domain_language` and `review_code`.

#### Changed
- `review_domain_language` starts from the whole picture, never from a single term. It opens with one complete proposal: the target structure of the change as a tree of folders and files, the classes and modules in them under the names it proposes, with the basics of their API, marked where it differs from the change as it stands; then the key names in use, the names a tree doesn't show, one line of reason per change (on a branch, its cost) and the choices that could go another way. The developer says what makes sense in the whole. A single name is discussed, with candidates, only when the developer picks it out. The `Structure` part of the `Domain and names` section and of the change plan is that tree.
- `skills/review_domain_language/references/intention-revealing-names.md`: two more weaknesses are flagged by rule, so five in all.
  - Negative names (`not_classified?`, `invisible?`, `unexpected`): the code soon asks the opposite and reads `!not_classified?`. A name states the positive side (`classified?`, `visible?`, `expected`) and the caller negates it; the other side, when the code needs it as a thing of its own, gets a word for what it is (`awaiting_classification`).
  - Presentation words in domain names (`page`, `screen`, `view`, `widget`, …): a class of the domain or of processing doesn't borrow them. They stay where the class really is presentation, or where the word is the business's own thing.
- `create_plan` reads the principle file before it presents design options, and every name the plan sets follows it and the project's language: a plan sets the names the code will carry. `iterate_plan` does the same when it adds or changes phases and sets names, and also follows the plan's `Domain and names` section when it has one. `implement_plan` reads it before writing code, for the names the plan doesn't list. This reverses 1.2.0, which kept the principle out of `create_plan` and left `iterate_plan` unchanged.
- `review_code` notes the clock at step boundaries, with `date` in front of commands it runs anyway, so a timing breakdown is measured when the developer asks for one. The report carries no timings unless asked.
- README: the whole-picture opening in the flow description, the workflow diagram and the `review_domain_language` command; the naming principle in `create_plan`, `iterate_plan` and `implement_plan`; the clock in `review_code`.

## [1.4.0] — 2026-12-30

### rpi-v2: 1.1.0 → 1.2.0 (minor)

An optional step for the flow, at two points: `research_codebase` → `create_plan` → [`review_domain_language plan`] → `iterate_plan` → `implement_plan` → `review_code` → [`review_domain_language branch`] → `implement_plan` on the change plan.

#### Added
- `review_domain_language` skill (`/rpi-v2:review_domain_language plan <plan-path> [instructions]`, `/rpi-v2:review_domain_language branch [base-branch] [plan-path] [instructions]`, `/rpi-v2:review_domain_language <change-plan-path> [what to reconsider]`), Visuality's own, under MIT. It makes sure one change, a plan or the branch that implements it, has not disturbed the project's domain language. Its scope is that one change; it is not an audit of an application's domain model.
  - It learns the language the project already speaks, mostly from the code around the change, and checks every name the change introduces against it: a new word for something the project already names, a project word given a second meaning, an existing name whose meaning the change has shifted, a kind of thing named against the project's pattern.
  - It judges each name by one principle, intention-revealing names as in Eric Evans's Domain-Driven Design: a line that uses a name says what is going on when read once, without the source or a comment. Generic words (`Reader`, `Manager`, `Handler`, `Data`, …), words used as both a noun and a verb or for several concepts, and names that need a comment are flagged by rule; a new class that can't be named clearly may have more than one responsibility, and a word doing many jobs may want a module or namespace.
  - It is a conversation with the developer and never runs without one: it shows the change's vocabulary beside the project's, offers two or three candidates for a name, each in a line of use, with a recommendation and, on a branch, what each costs, in plain text and one topic at a time. The developer steers, brings their own names and decides.
  - It writes only when the developer says so, and only under `thoughts/`: it never changes code and never commits. On a plan, it applies the names throughout the plan and adds a `Domain and names` section: how the change fits the project's language, the name map, and naming rules for the names the plan doesn't list. On a branch, which also covers the names invented during implementation, it writes a change plan under `thoughts/shared/plans/` in `create_plan`'s structure for `implement_plan` to run in a fresh session, always a plan however small: renames and moves only, one concept per phase, code-only renames first, with migrations and the names other systems or a language model depend on in phases of their own that state what has to be verified again.
  - Either document can be reopened with the skill in a fresh session: it reads what was decided, what was left undecided and what has changed since, and updates the document in place.
- `skills/review_domain_language/references/intention-revealing-names.md`: the principle in one file that stands alone, so other skills can point to it.

#### Changed
- `implement_plan` follows the plan's `Domain and names` section and the principle file for the names a plan doesn't list.
- `create_plan` and `review_code` mention `review_domain_language` as a possible next step. `iterate_plan` is unchanged.
- README: the optional step in the flow description and the workflow diagram, and the `review_domain_language` command.

## [1.3.0] — 2026-12-29

### rpi-v2: 1.0.1 → 1.1.0 (minor)

A fifth step for the flow: `research_codebase` → `create_plan` → `iterate_plan` → `implement_plan` → `review_code`.

#### Added
- `review_code` skill (`/rpi-v2:review_code [base-branch] [PR number] [plan-path] [instructions]`), Visuality's own, under MIT. It reviews a whole branch against the merge-base with its base branch (given or detected; a PR number only names the review), after loading the project's own practices wherever they live: `CLAUDE.md` / `CLAUDE.local.md` and other agents' rule files (`AGENTS.md`, Copilot and Cursor instructions), the project's own review skills under `.claude/skills/` (their standards and severity rules apply; the workflow stays this skill's) and other skills covering the stack, standards folders such as `agent-os/standards/` and ADRs, linter configs, and the plan or research the branch implements; where nothing is written, the existing code's patterns, and it asks where standards live when they seem to be out of reach. It checks correctness, security and data exposure, the project's conventions, tests and delivery against the plan, without assuming a stack. Each finding is fixed or reported with a reason; it asks the developer, one plain-text question at a time, only when a fix would change their decision or it can't judge. It runs the project's checks and commits fixes on top, following the project's CI-skip convention and updating orientation docs in the last commit; it never attributes commits to Claude, never rewrites commits, discards uncommitted work, commits `thoughts/` or writes to GitHub. It ends with a report of every finding, the commits, the check results and what is left for the developer, then stays open: the developer shapes the review further and the skill follows up in new commits.

#### Changed
- README: the five-step flow, a code review session in the workflow diagram, and the `review_code` command.
- `implement_plan` and `validate_plan` point to `review_code` as the next step.
- No forced models in the skills: the model is the session's choice. Removed `model: opus` from `create_plan`, `iterate_plan` and `research_codebase`, and `--model opus` from `session-start`, which now starts a worker on Claude Code's default model (pass `--model` among its claude flags to choose one).

## [1.2.1] — 2026-12-19

### rpi-v2: 1.0.0 → 1.0.1 (patch)

License compliance. Thirteen of the plugin's files come from [HumanLayer](https://github.com/humanlayer/humanlayer)'s `.claude/` and `hack/` directories, which are under the Apache License 2.0; upstream rpi ships them under MIT alone. No change in behavior.

#### Added
- `LICENSE-APACHE` (the Apache License 2.0) and `NOTICE`, which credits HumanLayer and lists the derived files.
- A one-line notice in each derived file that hoblin and Visuality modified it. `skills/commit/SKILL.md` is HumanLayer's file unmodified and gets none.

#### Changed
- `license` in `plugin.json` and `marketplace.json`: `MIT` → `MIT AND Apache-2.0`.
- The plugin README's license line names both licenses.

### Marketplace

- The root `LICENSE` is now the plain MIT text, so GitHub detects it. The note on per-plugin LICENSE files moved to the README's License section, which lists each plugin's license.

## [1.2.0] — 2026-12-10

### rpi-v2: 1.0.0 (initial)

Port of [hoblin](https://github.com/hoblin)'s `rpi` plugin from [hoblin/claude-ruby-marketplace](https://github.com/hoblin/claude-ruby-marketplace) as of rpi 2.1.0 (commit `15b4371`), the last version before rpi 3.0 dropped `create_plan`, `iterate_plan`, `implement_plan`, `validate_plan` and `commit`. As hoblin's README says, the workflow is adapted from HumanLayer's [Advanced Context Engineering for Coding Agents](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents). MIT-licensed by hoblin; the upstream LICENSE ships in the plugin folder.

#### Added
- Skills: `brainstorm`, `commit`, `copilot-assisted-feature-delivery`, `create_handoff`, `create_note`, `create_plan`, `document-code`, `feature`, `gh-issue`, `implement_plan`, `iterate_plan`, `manager`, `research_codebase`, `resume_handoff`, `review-pr`, `self-reviewed-feature-delivery`, `sessions`, `thoughts_init`, `validate_plan`, `worker`.
- Agents: `codebase-analyzer`, `codebase-pattern-finder`, `documentation-researcher`, `review-docs`, `review-generic`, `review-performance`, `review-rails`, `review-tests-minitest`, `review-tests-rspec`, `review-ticket-delivery`, `thoughts-analyzer`, `web-search-researcher`.
- Executables in `bin/` (`session-*`, `session2md`, `rpi-v2-spec-metadata`) and the SessionStart hook that lists them.

#### Changed from upstream
- Plugin and namespace renamed `rpi` → `rpi-v2` (`/rpi-v2:create_plan`, `rpi-v2:codebase-analyzer`, …), so its commands and agents never clash with `rpi` 3.x's.
- Thoughts live in a plain `./thoughts/` directory per repository instead of a `~/thoughts` git repository with symlinks. `thoughts-sync`, `thoughts-status`, `thoughts-init-repo` and every sync step are removed; `thoughts_init` only creates `./thoughts/shared/{handoffs,plans,research,notes}` and leaves `.gitignore` alone.
- `spec-metadata` moves to `bin/rpi-v2-spec-metadata`.
- `research_codebase` drops its notes on HumanLayer's `./thoughts/searchable/` hard-link directory, which this layout doesn't have.
- The plugin README lists `gh-issue`, which upstream's README left out.

## [1.1.0] — 2026-04-21

### rails-testing-v8: 1.0.0 → 1.1.0 (minor)

Reference-tree restructuring for token efficiency. No change in target-library coverage — still projects the Rails 8.1.3 testing guide.

#### Changed
- Split `references/writing-tests.md` (457 lines) into three focused files: `writing-tests.md` (first-test tutorial + TDD walkthrough only), `assertions.md` (Minitest non-obvious entries + Rails-specific assertions + test-case superclasses), and `test-runner.md` (`bin/rails test` invocations and flags). Agents now load only the topic they need.
- Trimmed the Minitest assertions table to non-obvious entries (`assert_same`, `assert_empty`, `assert_in_delta`, `assert_in_epsilon`, `assert_throws`, `assert_operator`, `assert_predicate`, and their `_not_` counterparts); the well-known assertions (`assert`, `assert_equal`, `assert_nil`, `assert_raises`, `assert_includes`, etc.) link out to the minitest API docs instead of duplicating them.
- Collapsed four near-duplicate `assert_enqueued_email_with` examples in `mailer-tests.md` to two: the positional-args form (with an inline comment covering the keyword-arg variant) and the `params:` + `args:` parameterized form (with a trailing NOTE covering the `UserMailer.with(to: …)` alternative).
- Trimmed duplicate `bin/rails test` session-output blocks in `writing-tests.md`, `test-runner.md`, and `controller-tests.md` — one fail-run + one pass-run per teaching moment; subsequent confirmations use prose.

#### Removed
- `## Source traceability` sections from every `references/*.md` file. Re-audits regenerate citations against the pinned `rails/rails@v8.1.3` source rather than relying on stored tables; prior tables remain available in git history if needed as a starting point.
- `Rails version: **8.1.3**.` footer from every `references/*.md` file (version remains in `SKILL.md` frontmatter as `rails_version: "8.1.3"`).

## [1.0.0] — initial release

### rails-testing-v8: 1.0.0 (initial)

Projects the official [Rails 8.1.3 testing guide](https://guides.rubyonrails.org/testing.html) as an auto-invoked Claude Code skill, with every claim verified against `rails/rails@v8.1.3` source.

#### Added
- `SKILL.md` with TRIGGER/SKIP auto-invocation rules and a scenario-to-reference routing table.
- 16 on-demand references covering: writing tests, test database + fixtures, model tests, controller tests, integration tests, system tests (Capybara), test helpers, route tests, view tests, mailer tests, job tests, Action Cable tests, CI, parallel testing, eager-loading tests, and error-rescue + time-dependent testing.
- Per-reference source-traceability tables citing Rails source at the `v8.1.3` tag (extracted in 1.1.0; available in git history).
