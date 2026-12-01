# Trimmed Everything Claude Code (ECC) set

A stack-focused subset of [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code)
for Expo / React Native, TypeScript and Python projects.

- Source commit: `4adeee6732a12d1540f49a4d50a38ce8c97f9a53` (19 Nov 2026, ECC v2.2.3)
- License: MIT, copyright Affaan Mustafa (see `ECC-LICENSE`)

## Install

Copy the `.claude` folder into the root of a project. If the project already
has a `.claude` folder, merge the `agents`, `skills` and `rules` subfolders
into it. Restart Claude Code in that project.

To use it in every project instead, copy the same three subfolders into
`~/.claude/`.

## What is included

**Agents (72, the full upstream set)** in `.claude/agents/`

Core agents for this stack (10): planner, architect, tdd-guide,
code-reviewer, typescript-reviewer, react-reviewer, python-reviewer,
security-reviewer, build-error-resolver, refactor-cleaner

The other 62 are specialists (other languages, build fixers, networking,
open-source release, autonomous loops and so on), added on 1 Dec 2026 so
they are on hand when a project needs them. They are grouped by role in
`rules/ecc/common/agents.md`. To drop one, delete its file.

**Skills (11)** in `.claude/skills/`

react-native-patterns, react-patterns, react-testing, typescript-patterns,
python-patterns, python-testing, tdd-workflow, security-review,
verification-loop, coding-standards, search-first

**Rules (4 sets)** in `.claude/rules/ecc/`

common, typescript, react-native, python

## Changes from upstream

Everything is copied unmodified except two files:

1. `rules/ecc/common/agents.md` was rewritten to use bare agent names
   instead of the plugin's `ecc:` prefix, and to separate the ten core
   agents from the 62 specialists. The agent files themselves are unmodified.
2. `rules/ecc/common/git-workflow.md` had one note removed. It said ECC
   installs switch off the `Co-Authored-By` commit trailer, which does not
   apply to this manual copy.

## What is not included

- **Hooks.** ECC's hooks need its script runtime (64 scripts plus libraries)
  and are only practical through the full plugin. The `hooks.md` rule files
  are kept as guidance, but nothing runs automatically.
- **Slash commands, MCP server configs, and the other 317 skills.**
- Some files still mention things that are not installed: skills such as
  `fastapi-patterns`, `django-security`, `frontend-patterns`,
  `backend-patterns`, `iterative-retrieval`, `vue-patterns`, `seo`,
  `eval-harness` and `accessibility`; slash commands such as
  `/security-scan`, `/react-review` and `/harness-audit`; and the Context7
  and Playwright MCP servers used by `docs-lookup` and `gan-evaluator`.
  Agents that rely on those work in a reduced way until they are added.
- **Context cost.** Claude Code loads the name and description of every
  agent into each session, so 72 agents use more context than ten.

## Things you may want to relax

The common rules are strict by design. For a personal project, consider
editing these in `rules/ecc/common/`:

- `testing.md` requires 80% coverage, tests written first, and unit,
  integration and end-to-end tests for everything.
- `code-review.md` makes a review mandatory after every code change.
- `development-workflow.md` asks for planning documents before coding.

The `planner` and `architect` agents are set to `model: opus`. Change that
line in their files if you want them on a cheaper model.
