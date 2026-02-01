# Claude Code Raycast Snippets

A collection of 28 Raycast snippets for [Claude Code](https://claude.ai/code) - Anthropic's CLI for Claude.

Quickly deploy headless commands, skill/agent templates, hook configurations, and MCP server setups.

## Installation

1. Download `claude-code-snippets.json`
2. Open Raycast → Extensions → Snippets
3. Click the gear icon → Import
4. Select the JSON file

## Usage

Type a keyword anywhere, then press **Tab** to expand. `{cursor}` marks where your cursor lands after expansion.

---

## Snippets

### Headless Commands

Run Claude non-interactively from terminal for automation, CI/CD, and scripting.

| Keyword | Description |
|---------|-------------|
| `cc-commit` | Auto-generate commit message from staged changes |
| `cc-review-pr` | Pipe PR diff to Claude for code review |
| `cc-fix-tests` | Run test suite and automatically fix failures |
| `cc-deploy` | Full deploy workflow: test → build → deploy → verify |
| `cc-explain` | Explain how a component/module works in the codebase |
| `cc-continue` | Continue the most recent Claude conversation |
| `cc-json` | Get structured JSON output, piped through jq |
| `cc-stream` | Real-time streaming for long responses |
| `cc-research` | Research prompt with web search and file access |
| `cc-refactor` | Refactor code for readability and maintainability |
| `cc-test` | Write comprehensive tests with edge cases |
| `cc-debug` | Debug an issue - find root cause and fix |

#### Example: Automated PR Review
```bash
# Expand cc-review-pr, replace {cursor} with PR number
gh pr diff 123 | claude -p "Review this PR for bugs, security issues, and code quality. Be specific about line numbers and provide actionable feedback." --output-format json
```

---

### Skill Templates

[Skills](https://code.claude.com/docs/en/skills) are reusable prompts Claude invokes automatically or you trigger with `/skill-name`.

| Keyword | Description |
|---------|-------------|
| `skill-basic` | Minimal skill with name, description, and instructions |
| `skill-user-only` | For side effects (deploy, send, delete) - only you can invoke |
| `skill-dynamic` | Injects live data using `!`command`` syntax |

**Location:** `~/.claude/skills/<name>/SKILL.md` (user) or `.claude/skills/<name>/SKILL.md` (project)

#### Example: Basic Skill
```markdown
---
name: review-code
description: Review code for best practices and issues
---

When reviewing code:
1. Check for security vulnerabilities
2. Look for performance issues
3. Verify error handling
4. Suggest improvements
```

#### Example: Dynamic Context Skill
```markdown
---
name: daily-standup
description: Generate standup summary
context: fork
agent: Explore
---

## Current State
- Git status: !`git status --short`
- Recent commits: !`git log --oneline -5`
- Branch: !`git branch --show-current`

## Task
Summarize what I worked on and what's next.
```

---

### Agent Templates

[Agents](https://code.claude.com/docs/en/sub-agents) are specialized AI assistants running in isolated contexts with custom prompts and tool access.

| Keyword | Description |
|---------|-------------|
| `agent-readonly` | Fast Haiku agent for analysis without modifications |
| `agent-full` | Sonnet agent with edit capabilities for implementing changes |

**Location:** `~/.claude/agents/<name>.md` (user) or `.claude/agents/<name>.md` (project)

#### Model Options
- `haiku` - Fast, cheap, good for read-only analysis
- `sonnet` - Balanced capability and speed
- `opus` - Most capable, slower
- `inherit` - Use same model as main conversation

---

### Hook Configurations

[Hooks](https://code.claude.com/docs/en/hooks) run shell commands at lifecycle events. Add to `~/.claude/settings.json` inside a `"hooks": {}` block.

| Keyword | Description |
|---------|-------------|
| `hook-notify-mac` | macOS desktop notification when Claude needs attention |
| `hook-notify-linux` | Linux notification (notify-send) |
| `hook-format` | Auto-run Prettier on every file Claude edits |
| `hook-protect` | Block edits to `.env`, credentials, secrets |
| `hook-compact` | Re-inject reminders after context compaction |
| `hook-complete` | Use Claude to verify all tasks done before stopping |

#### Example: settings.json with hooks
```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Claude needs attention\" with title \"Claude Code\"'"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "jq -r '.tool_input.file_path' | xargs npx prettier --write"
          }
        ]
      }
    ]
  }
}
```

#### Hook Events
| Event | When | Matcher |
|-------|------|---------|
| `SessionStart` | Session begins/resumes | `startup`, `resume`, `compact` |
| `PreToolUse` | Before tool executes | Tool name |
| `PostToolUse` | After tool succeeds | Tool name |
| `Notification` | Claude needs attention | Notification type |
| `Stop` | Claude finishes responding | (none) |

#### Exit Codes
- `0` = Allow action to proceed
- `2` = Block action (stderr message sent to Claude as feedback)

---

### MCP Server Commands

[MCP](https://code.claude.com/docs/en/mcp) connects Claude to external tools, databases, and APIs.

| Keyword | Description |
|---------|-------------|
| `mcp-http` | Add a remote HTTP MCP server |
| `mcp-auth` | Add HTTP server with Bearer token authentication |
| `mcp-stdio` | Add a local stdio server (npm package) |

#### Scopes
- `--scope local` - This project, your machine (default)
- `--scope project` - Shared via `.mcp.json` (commit to repo)
- `--scope user` - All your projects

#### Example: Add GitHub MCP
```bash
claude mcp add --transport http github https://api.githubcopilot.com/mcp/
```

---

### Plugin & Output Style Templates

| Keyword | Description |
|---------|-------------|
| `plugin-manifest` | `.claude-plugin/plugin.json` for shareable plugins |
| `output-style` | Custom output style to change Claude's response format |

---

## Quick Reference

### Headless Mode Flags
```bash
-p "prompt"              # Non-interactive mode
--allowedTools "X,Y,Z"   # Auto-approve specific tools
--output-format json     # Structured output
--continue               # Continue last conversation
--resume "session_id"    # Resume specific session
```

### Tool Permission Patterns
```bash
Bash                     # All bash commands
Bash(git *)              # Only git commands (space before * is important)
Bash(npm *),Bash(bun *)  # Multiple patterns
Read,Edit,Write          # File operations
```

### Useful Commands
```bash
/doctor       # Diagnose installation issues
/compact      # Reduce context size
/permissions  # Manage tool permissions
/hooks        # Configure hooks
/agents       # Manage agents
/mcp          # MCP server status & auth
```

---

## Documentation

- [Claude Code Docs](https://code.claude.com/docs)
- [Skills](https://code.claude.com/docs/en/skills)
- [Agents (Subagents)](https://code.claude.com/docs/en/sub-agents)
- [Hooks](https://code.claude.com/docs/en/hooks)
- [MCP](https://code.claude.com/docs/en/mcp)
- [Headless Mode](https://code.claude.com/docs/en/headless)

---

## Contributing

PRs welcome! Add useful snippets for common Claude Code workflows.

## License

MIT
