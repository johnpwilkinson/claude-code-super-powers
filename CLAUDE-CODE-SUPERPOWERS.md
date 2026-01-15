# Claude Code Superpowers: The Complete Arsenal

> How one developer turned Claude Code into a 50x productivity multiplier

---

## TL;DR for Leadership

**What is this?** A custom-configured AI development environment that transforms Claude Code from a basic coding assistant into an autonomous development platform with intelligent routing, multi-agent orchestration, and continuous learning.

**The numbers:**

| Component | Count | Location |
|-----------|-------|----------|
| **Agents** | 104 files across 22 categories | `~/.claude/agents/` |
| **Skills** | 68 files across 57 skill domains | `~/.claude/skills/` |
| **Commands** | 99 files across 7 categories | `~/.claude/commands/` |
| **MCP Servers** | 4 active integrations | Global config |

**Bottom line:** Work that previously required context-switching between tools, documentation sites, and manual processes now happens automatically. The system learns from every interaction and gets smarter over time.

---

## Table of Contents

1. [Quick Start](#quick-start)
2. [The Complete Inventory](#the-complete-inventory)
3. [How Intelligent Routing Works](#how-intelligent-routing-works)
4. [Skills vs Agents: When Each Triggers](#skills-vs-agents-when-each-triggers)
5. [Multi-Agent Swarms: The Complete Guide](#multi-agent-swarms-the-complete-guide)
6. [MCP Server Integrations](#mcp-server-integrations)
7. [Workflow Examples](#workflow-examples)
8. [The Jira Ticket Workflow](#the-jira-ticket-workflow)
9. [Quick Reference Cards](#quick-reference-cards)
10. [Links & Resources](#links--resources)

---

## Quick Start

### For the Impatient

Just talk naturally. The system routes automatically:

| You Say | What Happens |
|---------|--------------|
| "There's a bug in..." | → `systematic-debugging` skill + `debugger` agent |
| "Write tests for..." | → `testing-patterns` skill + `test-writer` agent |
| "Review this code" | → `code-reviewer` agent (Opus model) |
| "Design a system for..." | → `brainstorming` skill + `architect` agent |
| [Paste Figma URL] | → `figma-pixel-perfect` skill + Figma MCP |
| "Use the swarm to..." | → Multi-agent orchestration |
| `/standup` | → Git standup report |
| `/review` | → Comprehensive code review |

That's it. No memorization required. The routing table in `~/.claude/CLAUDE.md` handles the rest.

---

## The Complete Inventory

### Global Agents (104 files, 22 categories)

All agents live in `~/.claude/agents/` and are available in every project.

#### Core Agents (Root Level)

| Agent | Purpose | Model | Repo |
|-------|---------|-------|------|
| `architect.md` | System design, YAGNI/KISS/DRY | Opus | Custom |
| `code-reviewer.md` | PR reviews, quality audits | Opus | [wshobson/agents](https://github.com/wshobson/agents) |
| `debugger.md` | 4-phase bug investigation | Sonnet | Custom |
| `test-writer.md` | TDD, test coverage | Sonnet | Custom |
| `test-automator.md` | Test automation | Sonnet | [wshobson/agents](https://github.com/wshobson/agents) |
| `docs-architect.md` | Documentation architecture | Sonnet | [wshobson/agents](https://github.com/wshobson/agents) |
| `performance-engineer.md` | Performance optimization | Sonnet | [wshobson/agents](https://github.com/wshobson/agents) |
| `security-auditor.md` | Vulnerability assessment | Opus | [wshobson/agents](https://github.com/wshobson/agents) |
| `deployment-engineer.md` | CI/CD, deployment automation | Sonnet | [wshobson/agents](https://github.com/wshobson/agents) |
| `dx-optimizer.md` | Developer experience | Sonnet | [wshobson/agents](https://github.com/wshobson/agents) |
| `monorepo-architect.md` | Monorepo management | Sonnet | [wshobson/agents](https://github.com/wshobson/agents) |
| `architect-review.md` | Architecture review specialist | Opus | [wshobson/agents](https://github.com/wshobson/agents) |
| `tutorial-engineer.md` | Tutorial creation | Sonnet | [wshobson/agents](https://github.com/wshobson/agents) |

#### Agent Categories

| Category | Count | Purpose | Source |
|----------|-------|---------|--------|
| `consensus/` | 7 | Distributed consensus (CRDT, Raft, Byzantine) | [claude-flow](https://github.com/ruvnet/claude-flow) |
| `swarm/` | 3 | Swarm coordination (hierarchical, mesh, adaptive) | [claude-flow](https://github.com/ruvnet/claude-flow) |
| `core/` | 5 | Core functions (reviewer, researcher, tester, planner, coder) | [claude-flow](https://github.com/ruvnet/claude-flow) |
| `optimization/` | 5 | Performance (load balancer, resource allocator, benchmark) | [claude-flow](https://github.com/ruvnet/claude-flow) |
| `sublinear/` | 5 | Math-heavy (consensus, matrix, trading, pagerank) | [claude-flow](https://github.com/ruvnet/claude-flow) |
| `github/` | 13 | GitHub workflows (PR, issues, releases, actions) | [claude-flow](https://github.com/ruvnet/claude-flow) |
| `v3/` | 16 | V3 specialized (DDD, security, memory, SPARC) | [claude-flow](https://github.com/ruvnet/claude-flow) |
| `flow-nexus/` | 9 | Flow Nexus integrations (auth, sandbox, neural) | [claude-flow](https://github.com/ruvnet/claude-flow) |
| `templates/` | 9 | Template generators | [claude-flow](https://github.com/ruvnet/claude-flow) |
| `sparc/` | 4 | SPARC methodology phases | [claude-flow](https://github.com/ruvnet/claude-flow) |
| `testing/` | 2 | TDD London, production validation | [claude-flow](https://github.com/ruvnet/claude-flow) |
| `analysis/` | 2 | Code quality analysis | [claude-flow](https://github.com/ruvnet/claude-flow) |
| `goal/` | 2 | Goal-oriented action planning | [claude-flow](https://github.com/ruvnet/claude-flow) |

---

### Global Skills (68 files, 57 domains)

All skills live in `~/.claude/skills/` and activate based on context.

#### Development Skills

| Skill | Purpose | Triggers | Source |
|-------|---------|----------|--------|
| `typescript-strict/` | Strict TS patterns, no `any` | `.ts` files, "type error" | Custom |
| `react-patterns/` | Modern React hooks, memoization | `.tsx` files, "component" | Custom |
| `aws-lambda/` | Lambda patterns, middy middleware | "lambda", "serverless" | Custom |
| `testing-patterns/` | Jest/RTL, factory functions | "test", "spec", "jest" | [ChrisWiles/claude-code-showcase](https://github.com/ChrisWiles/claude-code-showcase) |
| `systematic-debugging/` | 4-phase methodology | "bug", "error", "broken" | [ChrisWiles/claude-code-showcase](https://github.com/ChrisWiles/claude-code-showcase) |
| `test-driven-development/` | RED-GREEN-REFACTOR | "tdd", "test first" | [obra/superpowers](https://github.com/obra/superpowers) |
| `e2e-testing-patterns/` | Playwright/Cypress | "e2e", "playwright" | [wshobson/agents](https://github.com/wshobson/agents) |
| `sql-optimization-patterns/` | Query optimization | "sql", "query", "slow" | [wshobson/agents](https://github.com/wshobson/agents) |
| `error-handling-patterns/` | Error handling | "error handling" | [wshobson/agents](https://github.com/wshobson/agents) |
| `auth-implementation-patterns/` | Auth (JWT, OAuth) | "auth", "login" | [wshobson/agents](https://github.com/wshobson/agents) |

#### Workflow Skills

| Skill | Purpose | Triggers | Source |
|-------|---------|----------|--------|
| `brainstorming/` | Design exploration | "design", "approach" | [obra/superpowers](https://github.com/obra/superpowers) |
| `writing-plans/` | Implementation planning | "plan", "steps" | [obra/superpowers](https://github.com/obra/superpowers) |
| `executing-plans/` | Plan execution with checkpoints | "execute plan" | [obra/superpowers](https://github.com/obra/superpowers) |
| `pair-programming/` | AI pair programming | "pair", "together" | [claude-flow](https://github.com/ruvnet/claude-flow) |
| `sparc-methodology/` | SPARC phases | "sparc" | [claude-flow](https://github.com/ruvnet/claude-flow) |

#### Document Generation Skills

| Skill | Purpose | Triggers | Source |
|-------|---------|----------|--------|
| `pdf/` | Generate PDF reports | "pdf", "generate pdf" | [anthropics/skills](https://github.com/anthropics/skills) |
| `xlsx/` | Create Excel spreadsheets | "excel", "spreadsheet" | [anthropics/skills](https://github.com/anthropics/skills) |
| `docx/` | Generate Word documents | "word doc", "document" | [anthropics/skills](https://github.com/anthropics/skills) |
| `pptx/` | Create presentations | "powerpoint", "slides" | [anthropics/skills](https://github.com/anthropics/skills) |
| `doc-coauthoring/` | Document collaboration | "co-author" | [anthropics/skills](https://github.com/anthropics/skills) |

#### Infrastructure Skills

| Skill | Purpose | Triggers | Source |
|-------|---------|----------|--------|
| `git-standup/` | Git activity analysis | `/standup` | Custom |
| `git-advanced-workflows/` | Rebasing, cherry-picking | "rebase", "cherry-pick" | [wshobson/agents](https://github.com/wshobson/agents) |
| `monorepo-management/` | Turborepo/Nx patterns | "monorepo" | [wshobson/agents](https://github.com/wshobson/agents) |
| `turborepo-caching/` | Turborepo optimization | "turborepo" | [wshobson/agents](https://github.com/wshobson/agents) |
| `nx-workspace-patterns/` | Nx workspace | "nx" | [wshobson/agents](https://github.com/wshobson/agents) |
| `bazel-build-optimization/` | Bazel builds | "bazel" | [wshobson/agents](https://github.com/wshobson/agents) |

#### Design Skills

| Skill | Purpose | Triggers | Source |
|-------|---------|----------|--------|
| `figma-pixel-perfect/` | Figma to React/Tailwind | Figma URL | Custom |
| `tailwind-design-system/` | Design systems | "tailwind", "design system" | [wshobson/agents](https://github.com/wshobson/agents) |

#### Advanced Skills (Claude-Flow V3)

| Skill | Purpose | Source |
|-------|---------|--------|
| `swarm-orchestration/` | Multi-agent coordination | [claude-flow](https://github.com/ruvnet/claude-flow) |
| `swarm-advanced/` | Advanced swarm patterns | [claude-flow](https://github.com/ruvnet/claude-flow) |
| `agentdb-vector-search/` | Semantic search | [claude-flow](https://github.com/ruvnet/claude-flow) |
| `agentdb-learning/` | Reinforcement learning | [claude-flow](https://github.com/ruvnet/claude-flow) |
| `agentdb-memory-patterns/` | Persistent memory | [claude-flow](https://github.com/ruvnet/claude-flow) |
| `reasoningbank-intelligence/` | Adaptive learning | [claude-flow](https://github.com/ruvnet/claude-flow) |
| `verification-quality/` | Truth scoring | [claude-flow](https://github.com/ruvnet/claude-flow) |

---

### Global Commands (99 files, 7 categories)

All commands live in `~/.claude/commands/` and are invoked with `/command-name`.

#### Root Commands (14)

| Command | Purpose | Usage |
|---------|---------|-------|
| `/review` | Comprehensive code review | Before PRs |
| `/fix-github-issue` | Auto-fix GitHub issues | `/fix-github-issue 123` |
| `/standup` | Git standup report | Daily standups |
| `/team-standup` | Enhanced team standup | Team meetings |
| `/team-sprint-planning` | Sprint planning facilitation | Sprint kickoffs |
| `/team-architecture-review` | 15-step architecture review | Design reviews |
| `/team-retrospective` | Data-driven retrospective | Sprint retros |
| `/log-dev` | Document development session | End of sessions |
| `/deploy` | Deploy to staging/production | `/deploy staging` |
| `/pr` | Create pull request | After features |
| `/test-coverage` | Analyze test coverage | Quality checks |
| `/claude-flow-help` | Claude-Flow documentation | Reference |
| `/claude-flow-memory` | Memory operations | Context management |
| `/claude-flow-swarm` | Swarm operations | Multi-agent tasks |

#### Command Categories

| Category | Count | Purpose |
|----------|-------|---------|
| `sparc/` | 32 | SPARC methodology phases |
| `github/` | 19 | GitHub operations |
| `hooks/` | 8 | Hook management |
| `analysis/` | 7 | Code analysis |
| `automation/` | 7 | Automation workflows |
| `optimization/` | 6 | Performance optimization |
| `monitoring/` | 6 | System monitoring |

---

## How Intelligent Routing Works

The system uses a routing table defined in `~/.claude/CLAUDE.md` to automatically select skills, agents, and models based on what you say.

### The Routing Pipeline

```
Your Input → Pattern Detection → Skill Loading → Agent Selection → Model Selection → Execution
```

### Pattern Detection

Keywords and patterns trigger automatic loading:

#### Debugging Patterns

| Pattern | Skill Loaded | Agent Spawned |
|---------|--------------|---------------|
| "bug", "error", "broken", "not working" | `systematic-debugging` | `debugger` |
| "crash", "failing", "exception" | `systematic-debugging` | `debugger` |
| Stack traces in input | `systematic-debugging` | `debugger` |
| "investigate", "root cause" | `systematic-debugging` | `debugger` |

**What happens:** The 4-phase methodology activates (Reproduce → Isolate → Identify → Fix). No guessing.

#### Testing Patterns

| Pattern | Skill Loaded | Agent Spawned |
|---------|--------------|---------------|
| "test", "spec", "jest", "vitest" | `testing-patterns` | `test-writer` |
| "tdd", "test first", "red green" | `test-driven-development` | `test-writer` |
| Working in `*.test.ts`, `*.spec.ts` | `testing-patterns` | - |
| "e2e", "playwright", "cypress" | `e2e-testing-patterns` | - |
| "coverage" | `testing-patterns` | `test-writer` |

**What happens:** Factory patterns, proper mocking, behavior-driven descriptions automatically applied.

#### Design Patterns

| Pattern | Skill Loaded | Agent Spawned |
|---------|--------------|---------------|
| Figma URL (`figma.com/design/...`) | `figma-pixel-perfect` | - |
| "implement design", "pixel perfect" | `figma-pixel-perfect` | - |
| "shadcn", "ui component" | `tailwind-design-system` | - |
| "design", "architect", "approach" | `brainstorming` | `architect` |

**What happens for Figma:**
1. MCP calls `get_design_context` for CSS
2. MCP calls `get_variable_defs` for tokens
3. Generates pixel-perfect React/Tailwind code

#### Code Quality Patterns

| Pattern | Skill Loaded | Agent Spawned |
|---------|--------------|---------------|
| "review", "code review" | `code-review-excellence` | `code-reviewer` |
| "security", "vulnerability" | - | `security-auditor` |
| "performance", "slow", "optimize" | - | `performance-engineer` |
| "refactor" | - | `architect` |

#### Planning Patterns

| Pattern | Skill Loaded | Agent Spawned |
|---------|--------------|---------------|
| "plan", "implementation plan" | `writing-plans` | `planner` |
| "execute plan", "implement the plan" | `executing-plans` | - |
| "brainstorm", "explore options" | `brainstorming` | - |

#### Document Patterns

| Pattern | Skill Loaded |
|---------|--------------|
| "pdf", "generate pdf" | `pdf` |
| "excel", "spreadsheet", "xlsx" | `xlsx` |
| "word doc", "document", "docx" | `docx` |
| "powerpoint", "presentation" | `pptx` |

---

### Model Selection

The routing system also optimizes model selection:

| Task Type | Model | Why |
|-----------|-------|-----|
| Quick lookups, exploration | Haiku | Fast, cheap |
| Standard implementation | Sonnet | Balanced |
| Test writing | Sonnet | Reliable patterns |
| Debugging | Sonnet | Methodical |
| Code review | **Opus** | Deep understanding |
| Architecture decisions | **Opus** | Complex reasoning |
| Security audits | **Opus** | Thoroughness critical |

---

## Skills vs Agents: When Each Triggers

### Skills = Knowledge Modules

**What they are:** Domain expertise that loads into the current context.

**How they trigger:**
- **Loosely** via keyword matching
- Keywords in your prompt activate relevant skills
- Multiple skills can load simultaneously
- They augment Claude's knowledge without spawning subprocesses

**Examples:**
```
You: "Write a Lambda function that processes SQS messages"
     ↓
     Pattern: "Lambda" + "SQS"
     ↓
     Skill loaded: aws-lambda
     ↓
     Claude now knows: middy middleware, cold start optimization,
                       batch processing, proper error handling
```

### Agents = Specialized Workers

**What they are:** Separate AI instances with focused capabilities.

**How they trigger:**
- **More deterministically** via task complexity detection
- Complex multi-step tasks spawn agents
- Agents have constrained tool access
- They work "off to the side" preserving main context

**Examples:**
```
You: "Review all the authentication code for security issues"
     ↓
     Pattern: "review" + "security"
     ↓
     Agent spawned: security-auditor (Opus)
     ↓
     Agent works independently, returns findings
```

### The Decision Tree

```
┌─────────────────────────────────────────────┐
│              Your Request                    │
└─────────────────┬───────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────┐
│         Does it need specialized            │
│         knowledge/patterns?                 │
└─────────────────┬───────────────────────────┘
                  │
          ┌───────┴───────┐
          │               │
          ▼               ▼
         YES              NO
          │               │
          ▼               │
┌─────────────────┐       │
│  LOAD SKILL(S)  │       │
└────────┬────────┘       │
         │                │
         ▼                ▼
┌─────────────────────────────────────────────┐
│         Is this a complex, multi-step       │
│         task requiring focused work?        │
└─────────────────┬───────────────────────────┘
                  │
          ┌───────┴───────┐
          │               │
          ▼               ▼
         YES              NO
          │               │
          ▼               ▼
┌─────────────────┐ ┌─────────────────┐
│  SPAWN AGENT    │ │  HANDLE INLINE  │
└─────────────────┘ └─────────────────┘
```

### Explicit Triggers

You can always explicitly invoke:

**For Skills:**
```
"Use the systematic-debugging skill to investigate this"
"Apply aws-lambda patterns to this function"
```

**For Agents:**
```
"Use the security-auditor agent to review this code"
"Have the architect agent design this system"
```

---

## Multi-Agent Swarms: The Complete Guide

### What is a Swarm?

A **swarm** is multiple AI agents working in parallel on different aspects of a task, coordinated by an orchestrator.

### When to Use Swarms

| Scenario | Use Swarm? | Why |
|----------|------------|-----|
| Simple bug fix | No | Single agent sufficient |
| New feature with tests | **Yes** | Parallel: coder + tester + reviewer |
| Large refactoring | **Yes** | Multiple files, needs coordination |
| Security audit | **Yes** | Multiple domains to check |
| Architecture design | Maybe | Depends on complexity |

### How to Trigger Swarms

**Explicit triggers (guaranteed):**
```
"Use the swarm to implement this feature"
"Spawn a swarm for this task"
"Use parallel agents to..."
"Use multi-agent orchestration"
```

**Implicit triggers (detected automatically):**
- Tasks spanning 3+ files
- Complex system design
- Multi-domain concerns (e.g., security + performance + testing)

### Swarm Topologies

#### Hierarchical (Anti-Drift, Recommended)

```
              ┌─────────────┐
              │ Coordinator │
              └──────┬──────┘
         ┌──────────┼──────────┐
         ▼          ▼          ▼
    ┌────────┐ ┌────────┐ ┌────────┐
    │ Worker │ │ Worker │ │ Worker │
    └────────┘ └────────┘ └────────┘
```

**Best for:** Focused work, preventing agent drift, clear accountability
**Triggers:** Default for most tasks

#### Mesh (Peer-to-Peer)

```
    ┌────────┐     ┌────────┐
    │ Agent  │────│ Agent  │
    └───┬────┘     └────┬───┘
        │    ╲   ╱     │
        │     ╲ ╱      │
        │      ╳       │
        │     ╱ ╲      │
        │    ╱   ╲     │
    ┌───┴────┐     ┌────┴───┐
    │ Agent  │────│ Agent  │
    └────────┘     └────────┘
```

**Best for:** Creative exploration, brainstorming, multiple perspectives
**Triggers:** "explore", "brainstorm", "creative"

#### Adaptive (Self-Adjusting)

Automatically switches between hierarchical and mesh based on task needs.

**Best for:** Unknown complexity, evolving requirements
**Triggers:** Complex tasks without clear structure

### The Swarm Workflow

```
Step 1: Initialize
┌─────────────────────────────────────────────────────────────────┐
│ npx @claude-flow/cli@latest swarm init --topology hierarchical  │
└─────────────────────────────────────────────────────────────────┘

Step 2: Agents Spawn (Automatic)
┌─────────────────────────────────────────────────────────────────┐
│ 🔍 Researcher: Analyzing requirements and codebase              │
│ 🏗️ Architect: Designing implementation approach                 │
│ 💻 Coder: Implementing the solution                             │
│ 🧪 Tester: Writing comprehensive tests                          │
│ 👀 Reviewer: Code review and validation                         │
└─────────────────────────────────────────────────────────────────┘

Step 3: Parallel Execution
┌─────────────────────────────────────────────────────────────────┐
│ All agents work simultaneously, sharing findings via memory     │
└─────────────────────────────────────────────────────────────────┘

Step 4: Synthesis
┌─────────────────────────────────────────────────────────────────┐
│ Results combined, conflicts resolved, final output delivered    │
└─────────────────────────────────────────────────────────────────┘
```

### Swarm Examples

**Example 1: Feature Implementation**
```
You: "Use the swarm to implement user notifications with WebSocket support"

What happens:
1. Swarm initializes (hierarchical topology)
2. Researcher analyzes existing code patterns
3. Architect designs WebSocket integration
4. Coder implements server and client code
5. Tester writes unit and integration tests
6. Reviewer validates quality and security

Output: Complete feature with tests, documentation, and security review
```

**Example 2: Codebase Analysis**
```
You: "Spawn a swarm to analyze this codebase for performance issues"

What happens:
1. Multiple analyzers scan different areas in parallel
2. Performance-engineer identifies bottlenecks
3. Security-auditor checks for security implications
4. Findings aggregated and prioritized

Output: Prioritized list of issues with suggested fixes
```

### Swarm CLI Commands

```bash
# Initialize swarm (via bash or claude-flow commands)
npx @claude-flow/cli@latest swarm init --topology hierarchical --max-agents 8

# Check swarm status
npx @claude-flow/cli@latest swarm status

# Memory operations (share context between agents)
npx @claude-flow/cli@latest memory store --key "finding-1" --value "..." --namespace swarm
npx @claude-flow/cli@latest memory search --query "authentication patterns"
```

---

## MCP Server Integrations

### Currently Installed

| Server | Purpose | Status |
|--------|---------|--------|
| **context7** | Real-time documentation | Active |
| **figma** | Design-to-code | Active |
| **claude-flow** | Multi-agent orchestration | Available |
| **atlassian** | Jira/Confluence (NEW) | Needs config |

### Context7 - Real-Time Docs

**Source:** [upstash/context7](https://github.com/upstash/context7)

**What it does:** Fetches current documentation at runtime instead of relying on training data.

**When it activates:**
- Questions about library APIs
- Framework-specific questions
- "How do I use [library]"

**Supported libraries:** React, Next.js, MongoDB, Supabase, and 30+ more.

**Example:**
```
You: "How do I use React Query v5 for infinite scroll?"

Without Context7: Claude guesses (might be outdated)
With Context7: Fetches current React Query v5 docs, accurate answer
```

### Figma - Design to Code

**Source:** [figma/code-connect](https://github.com/figma/code-connect)

**What it does:** Connects Figma designs directly to code generation.

**Tools available:**
- `get_design_context` - Extract CSS and structure
- `get_variable_defs` - Get design tokens
- `get_screenshot` - Visual reference
- `get_code_connect_map` - Map to existing components

**When it activates:** Any Figma URL in your prompt

**Example:**
```
You: https://figma.com/design/abc123/LoginPage

What happens:
1. Extracts design specs (colors, spacing, typography)
2. Identifies components
3. Generates pixel-perfect React + Tailwind code
```

### Claude-Flow - Multi-Agent Orchestration

**Source:** [ruvnet/claude-flow](https://github.com/ruvnet/claude-flow)

**What it does:** Coordinates swarms of AI agents.

**Key tools:**
- `swarm_init` - Initialize multi-agent swarm
- `agent_spawn` - Create specialized agents
- `task_orchestrate` - Coordinate complex work
- `memory_*` - Persistent memory operations

**When to use:** Complex multi-step tasks, parallel work

### Atlassian - Jira/Confluence (NEW)

**Source:** [sooperset/mcp-atlassian](https://github.com/sooperset/mcp-atlassian)

**What it does:** Direct integration with Jira and Confluence.

**Tools available:**
- Search issues with JQL
- Get, create, update Jira issues
- Transition issue status
- Search Confluence pages
- Create/update Confluence pages

**Setup required:**

Create `~/.jira-credentials` or set environment variables:

```bash
export JIRA_URL="https://your-company.atlassian.net"
export JIRA_USERNAME="your.email@company.com"
export JIRA_API_TOKEN="your_api_token"  # Generate at https://id.atlassian.com/manage-profile/security/api-tokens
```

---

## Workflow Examples

### Workflow 1: Bug Reported in Slack/Standup

```
┌─────────────────────────────────────────────────────────────────┐
│ You: "Users are getting logged out randomly on mobile Safari"   │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│ [Auto-routing detects: "bug" + "logged out" + "randomly"]       │
│ [Loads: systematic-debugging skill]                             │
│ [Spawns: debugger agent]                                        │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│ PHASE 1: REPRODUCE                                              │
│ - Searching logs for logout events...                           │
│ - Pattern found: All Safari iOS 17.2, resume from background    │
├─────────────────────────────────────────────────────────────────┤
│ PHASE 2: ISOLATE                                                │
│ - Token refresh mechanism during app resume                     │
│ - Safari's aggressive tab suspension involved                   │
├─────────────────────────────────────────────────────────────────┤
│ PHASE 3: IDENTIFY                                               │
│ - ROOT CAUSE: Race condition in refresh logic                   │
│ - Two refresh calls fire, second invalidates first's token      │
├─────────────────────────────────────────────────────────────────┤
│ PHASE 4: FIX                                                    │
│ - [TDD skill activates: writes tests first]                     │
│ - Added mutex lock to refresh function                          │
│ - Added retry with exponential backoff                          │
│ - All tests passing                                             │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│ You: /review                                                    │
│ [Code-reviewer agent validates fix]                             │
│                                                                 │
│ You: /pr                                                        │
│ [PR created with proper description]                            │
└─────────────────────────────────────────────────────────────────┘
```

### Workflow 2: New Feature with Swarm

```
┌─────────────────────────────────────────────────────────────────┐
│ You: "Use the swarm to implement real-time notifications        │
│       with WebSocket support and push notifications"            │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│ [Explicit swarm trigger detected]                               │
│ [Swarm initializes: hierarchical topology, max 8 agents]        │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│ PARALLEL EXECUTION:                                             │
│                                                                 │
│ 🔍 Researcher          │ 🏗️ Architect          │ 💻 Coder      │
│ - Analyzing existing   │ - Designing WS arch   │ - Implementing │
│   notification code    │ - Defining contracts  │   server-side  │
│ - Checking patterns    │ - Planning fallbacks  │   components   │
│                        │                       │               │
│ 🧪 Tester              │ 👀 Reviewer           │               │
│ - Writing unit tests   │ - Monitoring quality  │               │
│ - Writing e2e tests    │ - Security checks     │               │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│ SYNTHESIS:                                                      │
│ ✓ WebSocket server with Socket.io                              │
│ ✓ React hooks for consuming notifications                      │
│ ✓ Push notification integration (FCM)                          │
│ ✓ Database schema for notification storage                     │
│ ✓ 94% test coverage                                            │
│ ✓ Security review passed                                       │
│ ✓ Performance: <50ms delivery latency                          │
└─────────────────────────────────────────────────────────────────┘
```

### Workflow 3: Design Implementation from Figma

```
┌─────────────────────────────────────────────────────────────────┐
│ You: "Implement this design:                                    │
│       https://figma.com/design/xyz789/UserProfile"              │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│ [Figma URL detected]                                            │
│ [Loads: figma-pixel-perfect skill]                              │
│ [MCP calls: get_design_context, get_variable_defs]              │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│ Design tokens extracted:                                        │
│ - Primary: #3B82F6                                              │
│ - Spacing: 16px grid                                            │
│ - Border radius: 8px                                            │
│ - Font: Inter, sizes 14/16/24                                   │
├─────────────────────────────────────────────────────────────────┤
│ Components identified:                                          │
│ - Avatar (maps to existing component)                           │
│ - ProfileCard (new)                                             │
│ - StatsGrid (new)                                               │
├─────────────────────────────────────────────────────────────────┤
│ Generated:                                                      │
│ - React components with Tailwind CSS                            │
│ - shadcn/ui integration where applicable                        │
│ - Responsive breakpoints                                        │
│ - Accessibility attributes                                      │
└─────────────────────────────────────────────────────────────────┘
```

### Workflow 4: Sprint Planning Session

```
┌─────────────────────────────────────────────────────────────────┐
│ You: /team-sprint-planning                                      │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│ [Command loads sprint planning workflow]                        │
│                                                                 │
│ 1. VELOCITY ANALYSIS                                            │
│    - Last sprint: 34 points completed                           │
│    - Average: 32 points (last 5 sprints)                        │
│    - Recommendation: Plan for 30-35 points                      │
│                                                                 │
│ 2. BACKLOG REVIEW                                               │
│    - [If Jira connected: fetches top priorities]                │
│    - Analyzes complexity of each item                           │
│    - Suggests point estimates                                   │
│                                                                 │
│ 3. CAPACITY PLANNING                                            │
│    - Team availability this sprint                              │
│    - Holiday/PTO considerations                                 │
│    - Risk factors                                               │
│                                                                 │
│ 4. SPRINT GOAL                                                  │
│    - Suggests cohesive sprint theme                             │
│    - Identifies dependencies                                    │
└─────────────────────────────────────────────────────────────────┘
```

### Workflow 5: End of Day

```
┌─────────────────────────────────────────────────────────────────┐
│ You: /standup                                                   │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│ # Standup - 2025-01-13                                          │
│                                                                 │
│ ## Yesterday                                                    │
│ - Implemented user authentication (4 commits)                   │
│ - Fixed pagination bug in dashboard (#127)                      │
│ - Added unit tests for AuthService (coverage: 78% → 92%)        │
│                                                                 │
│ ## Today                                                        │
│ - Working on: feature/api-caching                               │
│ - PR open: #131 (awaiting review)                               │
│                                                                 │
│ ## Blockers                                                     │
│ - None identified                                               │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│ You: /log-dev                                                   │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│ [Session documented to docs/DEVELOPMENT_LOG.md]                 │
│ - Summary of work                                               │
│ - Files changed                                                 │
│ - Architectural decisions                                       │
│ - Open TODOs                                                    │
└─────────────────────────────────────────────────────────────────┘
```

---

## The Jira Ticket Workflow

This is the complete workflow for going from a Jira ticket to completed PR.

### Prerequisites

Set your Jira credentials:

```bash
# Option 1: Environment variables
export JIRA_URL="https://your-company.atlassian.net"
export JIRA_USERNAME="your.email@company.com"
export JIRA_API_TOKEN="your_api_token"

# Option 2: Add to shell profile (~/.zshrc or ~/.bashrc)
echo 'export JIRA_URL="https://your-company.atlassian.net"' >> ~/.zshrc
echo 'export JIRA_USERNAME="your.email@company.com"' >> ~/.zshrc
echo 'export JIRA_API_TOKEN="your_api_token"' >> ~/.zshrc
```

Get your API token: [https://id.atlassian.com/manage-profile/security/api-tokens](https://id.atlassian.com/manage-profile/security/api-tokens)

### The Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│ STEP 1: Start Claude Code session, provide ticket               │
└─────────────────────────────────────────────────────────────────┘

You: "I'm working on PROJ-456: https://your-company.atlassian.net/browse/PROJ-456

This ticket is about implementing rate limiting for our API endpoints.
We need to:
- Add rate limiting middleware
- Configure limits per endpoint
- Return proper 429 responses
- Add headers showing remaining quota

Let's use a swarm to tackle this."

┌─────────────────────────────────────────────────────────────────┐
│ STEP 2: Claude fetches ticket details via Atlassian MCP         │
└─────────────────────────────────────────────────────────────────┘

[Atlassian MCP fetches PROJ-456 details]
- Ticket type: Story
- Priority: High
- Acceptance criteria loaded
- Related tickets linked
- Comments with additional context

┌─────────────────────────────────────────────────────────────────┐
│ STEP 3: Swarm initializes for parallel work                     │
└─────────────────────────────────────────────────────────────────┘

[Swarm init: hierarchical topology]

🔍 Researcher: Analyzing codebase for existing rate limiting, middleware patterns
🏗️ Architect: Designing rate limiting architecture (Redis vs in-memory vs hybrid)
💻 Coder: Ready to implement once design approved
🧪 Tester: Preparing test strategy
🔒 Security: Reviewing for security implications

┌─────────────────────────────────────────────────────────────────┐
│ STEP 4: Design review checkpoint                                │
└─────────────────────────────────────────────────────────────────┘

Claude: "The architect proposes:

Option A: Redis-based (distributed, scales horizontally)
Option B: In-memory with sliding window (simpler, single-instance)
Option C: Hybrid (Redis primary, in-memory fallback)

Based on your infrastructure (seen in docker-compose.yml),
I recommend Option A. Confirm?"

You: "Yes, go with Redis"

┌─────────────────────────────────────────────────────────────────┐
│ STEP 5: Implementation with TDD                                 │
└─────────────────────────────────────────────────────────────────┘

[test-driven-development skill activates]

1. Tests written first (RED)
2. Implementation (GREEN)
3. Refactor

Files created:
- src/middleware/rate-limiter.ts
- src/middleware/rate-limiter.test.ts
- src/config/rate-limits.ts

┌─────────────────────────────────────────────────────────────────┐
│ STEP 6: Quality checks                                          │
└─────────────────────────────────────────────────────────────────┘

You: /review

[code-reviewer agent (Opus) analyzes]
- TypeScript: ✓ No issues
- Security: ✓ No vulnerabilities
- Tests: ✓ 96% coverage
- Suggestion: Add Redis connection error handling

[Fix applied]

┌─────────────────────────────────────────────────────────────────┐
│ STEP 7: Create PR with Jira link                                │
└─────────────────────────────────────────────────────────────────┘

You: /pr

[PR created]
Title: feat(api): Add rate limiting middleware [PROJ-456]

Description:
## Summary
- Implements Redis-based rate limiting
- Configurable limits per endpoint
- Proper 429 responses with Retry-After header

## Test Plan
- [x] Unit tests passing
- [x] Integration tests passing
- [ ] Manual testing in staging

Fixes: PROJ-456

┌─────────────────────────────────────────────────────────────────┐
│ STEP 8: Update Jira ticket                                      │
└─────────────────────────────────────────────────────────────────┘

You: "Transition PROJ-456 to 'In Review' and add a comment with the PR link"

[Atlassian MCP updates ticket]
- Status: In Progress → In Review
- Comment added with PR link
- Time logged (optional)
```

### Quick Jira Commands

Once Atlassian MCP is configured, you can:

```
"Show me my open tickets"
→ Fetches issues assigned to you

"What's the status of PROJ-123?"
→ Gets ticket details

"Create a subtask under PROJ-456 for documentation"
→ Creates linked ticket

"Move PROJ-456 to Done"
→ Transitions ticket status

"Add a comment to PROJ-456: Implementation complete, PR ready"
→ Adds comment
```

---

## Quick Reference Cards

### Magic Phrases (Guaranteed Triggers)

| Say This | Get This |
|----------|----------|
| "There's a bug..." | 4-phase systematic debugging |
| "Write tests for..." | TDD with factory patterns |
| "Review this code" | Opus-level deep review |
| "Design a system for..." | Brainstorming + architecture |
| "Use the swarm to..." | Multi-agent parallel execution |
| "Implement this Figma..." | Pixel-perfect React code |
| "Generate a PDF of..." | PDF document creation |

### Slash Commands

| Command | Purpose |
|---------|---------|
| `/standup` | Git standup report |
| `/review` | Comprehensive code review |
| `/pr` | Create pull request |
| `/deploy staging` | Deploy to staging |
| `/log-dev` | Document session |
| `/fix-github-issue 123` | Auto-fix issue |
| `/team-sprint-planning` | Sprint planning |
| `/test-coverage` | Coverage analysis |

### When to Use Swarms

| Scenario | Command |
|----------|---------|
| New feature | "Use the swarm to implement..." |
| Major refactoring | "Spawn a swarm to refactor..." |
| Security audit | "Use parallel agents to audit..." |
| Complex analysis | "Use the swarm to analyze..." |

---

## Links & Resources

### Core Repositories

| Repo | What It Provides | Link |
|------|------------------|------|
| **Claude-Flow** | Multi-agent orchestration, 91+ agents, swarm system | [ruvnet/claude-flow](https://github.com/ruvnet/claude-flow) |
| **Anthropic Skills** | Official skills (PDF, XLSX, DOCX, PPTX) | [anthropics/skills](https://github.com/anthropics/skills) |
| **wshobson/agents** | 67 plugins, 99 agents, 107 skills | [wshobson/agents](https://github.com/wshobson/agents) |
| **Superpowers** | TDD, brainstorming, planning workflows | [obra/superpowers](https://github.com/obra/superpowers) |
| **Claude Code Showcase** | Systematic debugging, testing patterns | [ChrisWiles/claude-code-showcase](https://github.com/ChrisWiles/claude-code-showcase) |

### MCP Servers

| Server | Purpose | Link |
|--------|---------|------|
| **Context7** | Real-time documentation | [upstash/context7](https://github.com/upstash/context7) |
| **Figma MCP** | Design-to-code | [figma/code-connect](https://github.com/figma/code-connect) |
| **Atlassian MCP** | Jira/Confluence integration | [sooperset/mcp-atlassian](https://github.com/sooperset/mcp-atlassian) |
| **Official Atlassian** | Cloud-hosted (beta) | [Atlassian Remote MCP](https://www.atlassian.com/blog/announcements/remote-mcp-server) |

### Documentation

| Resource | Link |
|----------|------|
| **Claude Code Official** | [claude.com/claude-code](https://claude.com/claude-code) |
| **MCP Protocol** | [modelcontextprotocol.io](https://modelcontextprotocol.io) |
| **Awesome Claude Code** | [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) |

### API Tokens

| Service | Token Page |
|---------|------------|
| **Jira/Atlassian** | [id.atlassian.com/manage-profile/security/api-tokens](https://id.atlassian.com/manage-profile/security/api-tokens) |
| **GitHub** | [github.com/settings/tokens](https://github.com/settings/tokens) |

---

## Setup Summary

Everything is installed globally in `~/.claude/`:

```
~/.claude/
├── CLAUDE.md              # Auto-routing rules (THE BRAIN)
├── agents/                # 104 agent files, 22 categories
│   ├── architect.md
│   ├── code-reviewer.md
│   ├── debugger.md
│   ├── consensus/         # 7 consensus agents
│   ├── swarm/             # 3 swarm coordinators
│   ├── github/            # 13 GitHub agents
│   ├── v3/                # 16 V3 specialized agents
│   └── ...
├── skills/                # 68 skill files, 57 domains
│   ├── systematic-debugging/
│   ├── testing-patterns/
│   ├── aws-lambda/
│   ├── pdf/
│   └── ...
├── commands/              # 99 command files, 7 categories
│   ├── review.md
│   ├── standup.md
│   ├── sparc/             # 32 SPARC commands
│   ├── github/            # 19 GitHub commands
│   └── ...
└── hooks/                 # Hook scripts
```

MCP Servers (global):
- context7 (real-time docs)
- figma (design-to-code)
- claude-flow (multi-agent)
- atlassian (Jira/Confluence) - needs credentials

---

**This setup turns Claude Code into an autonomous development platform.**

The system routes automatically. Just describe what you need. The routing table, skills, agents, and MCP servers work together to select the right approach.

For complex tasks, say "use the swarm" to trigger multi-agent orchestration.

For Jira integration, set your credentials and paste ticket URLs directly into Claude Code.

---

*Setup location: `~/.claude/` (global)*
*Document updated: 2025-01-13*
*Total capabilities: 271 files (104 agents + 68 skills + 99 commands)*

**Your move, boss.**
