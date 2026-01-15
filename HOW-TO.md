# Claude Code Power User Guide

A practical guide to your Claude Code setup. Study this to understand the components and build efficient workflows.

---

## Table of Contents

1. [Understanding the Setup](#understanding-the-setup)
2. [Slash Commands](#slash-commands)
3. [Subagents](#subagents)
4. [Skills](#skills)
5. [Hooks](#hooks)
6. [MCP Servers](#mcp-servers)
7. [GitHub Actions](#github-actions)
8. [Workflows & Examples](#workflows--examples)
9. [Customization Guide](#customization-guide)

---

## Understanding the Setup

Your Claude Code configuration has two layers:

### Global Layer (`~/.claude/`)
Files here are available **in every project**. Use for:
- General-purpose commands you use everywhere
- Reusable agents and skills
- Cross-project workflows

### Project Layer (`./` or `testdir/`)
Files here are **project-specific**. Use for:
- Project context (`CLAUDE.md`)
- Project-specific hooks and commands
- CI/CD workflows

**Key principle**: Global = reusable tools. Project = context and specifics.

---

## Slash Commands

Slash commands are quick-access workflows. Type `/command` in Claude Code to run them.

### Global Commands (work anywhere)

#### `/review`
**Purpose**: Comprehensive code review of recent changes.

**When to use**:
- Before creating a PR
- After finishing a feature
- When you want a quality check

**Example**:
```
/review
```
Claude will analyze your recent changes for TypeScript issues, security vulnerabilities, test coverage, and best practices.

---

#### `/fix-github-issue`
**Purpose**: Automatically analyze and fix a GitHub issue.

**When to use**:
- When you're assigned an issue
- For bug fixes with clear descriptions
- Quick feature implementations

**Example**:
```
/fix-github-issue 123
```
Claude will:
1. Fetch issue #123 details
2. Find relevant code
3. Implement the fix
4. Create a commit
5. Push to a feature branch

---

#### `/log-dev`
**Purpose**: Document your development session.

**When to use**:
- End of a coding session
- After completing a feature
- When you want to capture decisions

**Example**:
```
/log-dev
```
Claude appends a structured entry to `docs/DEVELOPMENT_LOG.md` with:
- Summary of work done
- Files changed
- Architectural decisions
- Open TODOs

---

#### `/standup`
**Purpose**: Generate a standup report from git history.

**When to use**:
- Before daily standup meetings
- Monday mornings (auto-includes Friday's work)
- Weekly progress summaries

**Example**:
```
/standup
```
Output:
```markdown
# Standup - 2025-01-13

## Yesterday
- Implemented user authentication (3 commits)
- Fixed pagination bug in dashboard

## Today
- Working on: feature/api-caching

## Blockers
- None identified
```

---

### Project Commands (testdir-specific)

#### `/deploy`
**Purpose**: Deploy to staging or production.

**Example**:
```
/deploy staging
/deploy production
```
Runs pre-deployment checks (tests, types, build) then deploys.

---

#### `/pr`
**Purpose**: Create a pull request for current branch.

**Example**:
```
/pr
```
Claude pushes your branch and creates a PR with proper formatting.

---

#### `/test-coverage`
**Purpose**: Analyze test coverage and identify gaps.

**Example**:
```
/test-coverage
```
Generates a coverage report highlighting files that need more tests.

---

## Subagents

Subagents are specialized AI workers you can delegate tasks to. They preserve your main conversation context by doing work "off to the side."

### How to Use Subagents

Ask Claude to use an agent:
```
Use the code-reviewer agent to review the authentication module.
```

Or Claude may automatically suggest using one for appropriate tasks.

### Available Agents

#### `code-reviewer`
**Specialty**: Code quality analysis
**Best for**: PR reviews, code audits, finding issues
**Tools available**: Read, Grep, Glob (read-only)

```
Use the code-reviewer agent to analyze src/api/ for security issues.
```

---

#### `test-writer`
**Specialty**: Writing comprehensive tests
**Best for**: Adding test coverage, TDD
**Tools available**: Read, Grep, Glob, Write

```
Use the test-writer agent to add tests for the UserService class.
```

---

#### `architect`
**Specialty**: System design and planning
**Best for**: Planning features, refactoring strategies
**Tools available**: Read, Grep, Glob (read-only)

```
Use the architect agent to design an implementation plan for the caching system.
```

---

#### `debugger`
**Specialty**: Systematic bug investigation
**Best for**: Tracking down bugs, root cause analysis
**Tools available**: Read, Grep, Glob, Bash

```
Use the debugger agent to investigate why the login is failing intermittently.
```

---

### Why Use Agents?

| Benefit | Explanation |
|---------|-------------|
| **Context preservation** | Main conversation stays focused |
| **Constrained tools** | Agents only have tools they need |
| **Cost control** | Can use cheaper models for simple tasks |
| **Parallel work** | Multiple agents can work simultaneously |

---

## Skills

Skills provide specialized knowledge and patterns. They're like expertise modules Claude can tap into.

### How Skills Work

Skills are automatically loaded when relevant. You can also explicitly request them:

```
Use the typescript-strict skill while reviewing this code.
```

### Available Skills

#### `aws-lambda`
**Provides**: Lambda handler patterns, middy middleware, cold start optimization, SQS processing patterns.

**Loaded when**: Working on Lambda functions, serverless code.

**Key patterns it knows**:
- Handler structure with middy
- SDK client initialization (outside handler)
- Proper error handling with http-errors
- SQS batch processing with partial failures

---

#### `git-standup`
**Provides**: Git history analysis for standup reports.

**Loaded when**: Using `/standup` command or asking for git summaries.

**Handles**: Weekend logic (Monday shows Friday's work), commit grouping, branch context.

---

#### `typescript-strict`
**Provides**: Strict TypeScript patterns and best practices.

**Loaded when**: Writing or reviewing TypeScript code.

**Key patterns**:
- Avoiding `any` (use `unknown`, generics, type guards)
- Discriminated unions
- Branded types for type safety
- Utility types cheatsheet

---

#### `react-patterns`
**Provides**: Modern React patterns with hooks.

**Loaded when**: Working on React components.

**Key patterns**:
- Custom hooks (useQuery, useDebouncedValue, usePrevious)
- Performance optimization (memo, useCallback, useMemo)
- Context with reducers
- Error boundaries

---

## Hooks

Hooks are automated actions that run at specific points. Think of them as CI checks that run locally during development.

### Your Configured Hooks

Located in `.claude/settings.json`:

#### PostToolUse Hook (After file edits)
**Trigger**: After Claude edits any `.ts` or `.tsx` file
**Action**: Runs `tsc --noEmit` to check for TypeScript errors

**Why it matters**: Catches type errors immediately, not after you've made many changes.

---

#### Stop Hook (When Claude finishes)
**Trigger**: When Claude completes a task
**Action**: Runs linter and tests

**Why it matters**: Ensures quality before Claude says "done."

---

#### PreToolUse Hook (Before file edits)
**Trigger**: Before Claude edits any file
**Action**: Blocks edits to `.env`, `credentials`, `secret` files

**Why it matters**: Prevents accidental exposure of sensitive data.

---

### Customizing Hooks

Edit `.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "your-command-here"
          }
        ]
      }
    ]
  }
}
```

**Hook types**:
- `PreToolUse` - Before Claude uses a tool
- `PostToolUse` - After Claude uses a tool
- `Stop` - When Claude finishes working

---

## MCP Servers

MCP (Model Context Protocol) servers extend Claude's capabilities with external integrations.

### Your Configured Servers

Located in `.mcp.json`:

#### GitHub Server
**Provides**: GitHub API access
**Capabilities**: Issues, PRs, repo management

**Setup required**:
```bash
export GITHUB_TOKEN=your_token_here
```

**What you can do**:
```
Create a PR for this branch
List open issues labeled "bug"
Comment on PR #45
```

---

#### Filesystem Server
**Provides**: Enhanced file operations
**Capabilities**: File watching, bulk operations

---

#### Sequential Thinking Server
**Provides**: Complex problem decomposition
**Capabilities**: Step-by-step reasoning for complex tasks

**When it helps**: Architecture decisions, debugging complex issues, multi-step planning.

---

### Adding More MCP Servers

Edit `.mcp.json`:

```json
{
  "mcpServers": {
    "new-server": {
      "command": "npx",
      "args": ["-y", "@some/mcp-server"],
      "env": {
        "API_KEY": "${ENV_VAR_NAME}"
      }
    }
  }
}
```

**Popular MCP servers**:
- `@modelcontextprotocol/server-postgres` - Database queries
- `@modelcontextprotocol/server-slack` - Slack integration
- `@playwright/mcp-server` - Browser automation

---

## GitHub Actions

### Claude PR Review (`claude-pr-review.yml`)

**What it does**: Automatically reviews every PR with Claude.

**Setup**:
1. Add `ANTHROPIC_API_KEY` to repository secrets
2. Workflow runs on PR open/update

**Customization**: Edit `direct_prompt` in the workflow to change review focus.

---

### CI Workflow (`ci.yml`)

**What it does**: Standard CI pipeline.

**Jobs**:
1. `lint` - ESLint/code style
2. `typecheck` - TypeScript validation
3. `test` - Jest with coverage
4. `build` - Production build (only if all above pass)

---

## Workflows & Examples

### Workflow 1: Starting a New Feature

```bash
# 1. Create feature branch
git checkout -b feature/user-auth

# 2. Ask Claude to plan
"Use the architect agent to plan the user authentication implementation"

# 3. Implement with Claude
"Implement the login component based on the plan"

# 4. Review your work
/review

# 5. Log the session
/log-dev

# 6. Create PR
/pr
```

---

### Workflow 2: Fixing a Bug

```bash
# 1. Start with the issue
/fix-github-issue 42

# Or manually investigate
"Use the debugger agent to investigate why users can't reset passwords"

# 2. After fix, verify
/test-coverage

# 3. Create PR
/pr
```

---

### Workflow 3: Daily Development

```bash
# Morning: See what you did yesterday
/standup

# During development: Claude auto-runs TypeScript checks (hooks)

# Before committing: Quick review
/review

# End of day: Log your work
/log-dev
```

---

### Workflow 4: Code Review (for others' PRs)

```bash
# Pull the PR locally, then:
"Use the code-reviewer agent to review the changes in this PR"

# Or for specific concerns:
"Use the code-reviewer agent to check for security issues in the auth changes"
```

---

### Workflow 5: Adding Test Coverage

```bash
# 1. See current coverage
/test-coverage

# 2. Add tests for specific areas
"Use the test-writer agent to add tests for the PaymentService"

# 3. Verify improvement
/test-coverage
```

---

## Customization Guide

### Adding a New Global Command

Create `~/.claude/commands/your-command.md`:

```markdown
Description of what this command does.

## Steps

1. First step
2. Second step

## Example Output

What the output should look like.
```

Use with `/your-command`.

---

### Adding a New Agent

Create `~/.claude/agents/your-agent.md`:

```yaml
---
name: your-agent
description: What this agent does. When to use it.
model: sonnet  # or haiku for simple tasks
tools: Read, Grep, Glob  # limit to what's needed
---

You are a specialist in [domain].

## Your Focus

- Thing 1
- Thing 2

## How You Work

[Instructions for the agent]
```

---

### Adding a New Skill

Create `~/.claude/skills/your-skill/SKILL.md`:

```yaml
---
name: your-skill
description: What this skill provides.
allowed-tools: Read, Write, Bash(npm:*)
---

# Skill Name

## Patterns

[Code patterns and examples]

## Best Practices

[Guidelines]
```

---

### Project-Specific Customization

1. **Edit `CLAUDE.md`**: Add your actual tech stack, commands, conventions
2. **Add project commands**: Create `.claude/commands/` files for project workflows
3. **Tune hooks**: Adjust `.claude/settings.json` for your build tools
4. **Configure MCP**: Add servers for your integrations in `.mcp.json`

---

## Quick Reference Card

| Task | Command/Action |
|------|----------------|
| Code review | `/review` |
| Fix GitHub issue | `/fix-github-issue <number>` |
| Daily standup | `/standup` |
| Log session | `/log-dev` |
| Deploy | `/deploy staging` or `/deploy production` |
| Create PR | `/pr` |
| Check coverage | `/test-coverage` |
| Deep code review | Use `code-reviewer` agent |
| Write tests | Use `test-writer` agent |
| Plan feature | Use `architect` agent |
| Debug issue | Use `debugger` agent |

---

## Tips for Success

1. **Start with `CLAUDE.md`**: The better your project context, the better Claude's output.

2. **Use agents for focused work**: Don't let investigation pollute your main conversation.

3. **Trust the hooks**: They catch errors early. Don't disable them.

4. **Log your sessions**: `/log-dev` creates valuable documentation over time.

5. **Customize gradually**: Start with defaults, add customizations as you identify needs.

6. **Parallel agents**: For large tasks, run multiple agents in parallel (different terminals, git worktrees).

---

## Troubleshooting

### Commands not found
Ensure files are in correct location:
- Global: `~/.claude/commands/`
- Project: `./.claude/commands/`

### Hooks not running
Check `.claude/settings.json` syntax is valid JSON.

### MCP servers not connecting
1. Check environment variables are set
2. Verify server is installed: `npx -y @server/name --version`

### Agent not using expected tools
Review the `tools:` line in agent definition—agents only get listed tools.

---

*Last updated: 2025-01-12*
