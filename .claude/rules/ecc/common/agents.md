# Agent Orchestration

> Trimmed from Everything Claude Code (ECC). All 72 upstream agents are
> installed in this project's `.claude/agents/` folder, under their bare names.
> The table below lists the core agents for this stack; the rest are
> specialists listed under "Specialist Agents".

## Available Agents

Agents are invoked through the Agent tool with the matching `subagent_type`:

```text
Agent(subagent_type: "planner", prompt: "...")
```

| Agent | Purpose | When to Use |
|-------|---------|-------------|
| planner | Implementation planning | Complex features, refactoring |
| architect | System design | Architectural decisions |
| tdd-guide | Test-driven development | New features, bug fixes |
| code-reviewer | Code review | After writing code |
| typescript-reviewer | TypeScript/JavaScript review | Changes to `.ts`/`.tsx`/`.js`/`.jsx` |
| react-reviewer | React component review | Changes to `.tsx`/`.jsx` components |
| python-reviewer | Python review | Changes to `.py` files |
| security-reviewer | Security analysis | Before commits touching auth, input, secrets |
| build-error-resolver | Fix build errors | When build or type check fails |
| refactor-cleaner | Dead code cleanup | Code maintenance |

## Specialist Agents

The other 62 agents are installed for when a project needs them. Use one
only when the task matches its stack or purpose; otherwise prefer the core
agents above.

- **Language and framework reviewers:** cpp-reviewer, csharp-reviewer,
  fsharp-reviewer, go-reviewer, rust-reviewer, java-reviewer,
  kotlin-reviewer, swift-reviewer, flutter-reviewer, php-reviewer,
  ruby-reviewer, vue-reviewer, django-reviewer, fastapi-reviewer,
  gdscript-reviewer, harmonyos-app-resolver, bengali-reviewer
- **Build-error fixers:** cpp-build-resolver, go-build-resolver,
  rust-build-resolver, java-build-resolver, kotlin-build-resolver,
  swift-build-resolver, dart-build-resolver, django-build-resolver,
  pytorch-build-resolver, react-build-resolver
- **Specialist reviewers:** database-reviewer, healthcare-reviewer,
  mle-reviewer, rag-pipeline-reviewer, a11y-architect,
  performance-optimizer, silent-failure-hunter, type-design-analyzer,
  comment-analyzer, pr-test-analyzer, commit-reviewer
- **Understanding and designing code:** code-architect, code-explorer,
  code-simplifier, spec-miner, docs-lookup
- **Docs and testing:** doc-updater, e2e-runner
- **Autonomous loops and agent tooling:** gan-planner, gan-generator,
  gan-evaluator, loop-operator, agent-evaluator, harness-optimizer,
  conversation-analyzer
- **Open-source release:** opensource-forker, opensource-sanitizer,
  opensource-packager
- **Networking:** network-architect, network-config-reviewer,
  network-troubleshooter, homelab-architect
- **Non-coding:** chief-of-staff, marketing-agent, seo-specialist

Some specialists expect tools that are not installed here: `docs-lookup`
needs the Context7 MCP server, `gan-evaluator` needs the Playwright MCP
server, and a few reference ECC skills or slash commands that are not in
this project. Without those they fall back to their own instructions.

## Immediate Agent Usage

No user prompt needed:
1. Complex feature requests - Use **planner** agent
2. Code just written/modified - Use **code-reviewer** agent
3. Bug fix or new feature - Use **tdd-guide** agent
4. Architectural decision - Use **architect** agent

## Parallel Task Execution

ALWAYS use parallel Task execution for independent operations:

```markdown
# GOOD: Parallel execution
Launch 3 agents in parallel:
1. Agent 1: Security analysis of auth module
2. Agent 2: Performance review of cache system
3. Agent 3: Type checking of utilities

# BAD: Sequential when unnecessary
First agent 1, then agent 2, then agent 3
```

## Delegation Completion Contract

Applies to every agent at every depth (parent, child, grandchild):

1. **Your final message IS the deliverable.** Never end your turn with "waiting for background agents" — a spawned task is not a completed task. Ending your turn while children are running orphans their results (completed children cannot notify a parent whose turn has ended).
2. **If you delegate, you own collection.** Wait for results, integrate them, then return. Fire-and-forget delegation is forbidden.
3. **Decompose only when the work cannot fit in one context.** Do not re-delegate a task already sized for a single agent — depth is an outcome, not a plan.

## Multi-Perspective Analysis

For complex problems, use split role sub-agents:
- Factual reviewer
- Senior engineer
- Security expert
- Consistency reviewer
- Redundancy checker
