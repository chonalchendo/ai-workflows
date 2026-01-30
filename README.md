# AI Workflows

General-purpose AI assistant commands, agents, and skills for Claude Code and OpenCode.

## Structure

```
ai-workflows/
├── claude-config/           # Claude Code configuration
│   ├── commands/            # Slash commands (e.g., /architect)
│   ├── agents/              # Subagent definitions
│   └── skills/              # Invocable skills (e.g., /critical-thinking)
├── opencode-config/         # OpenCode configuration
│   ├── command/             # OpenCode commands
│   ├── agent/               # OpenCode agents
│   └── skill/               # OpenCode skills
└── README.md
```

## Installation

### Claude Code

Symlink the config folders to `~/.claude/`:

```bash
# Back up existing folders if needed
mv ~/.claude/commands ~/.claude/commands.backup 2>/dev/null
mv ~/.claude/agents ~/.claude/agents.backup 2>/dev/null
mv ~/.claude/skills ~/.claude/skills.backup 2>/dev/null

# Create symlinks
ln -s /path/to/ai-workflows/claude-config/commands ~/.claude/commands
ln -s /path/to/ai-workflows/claude-config/agents ~/.claude/agents
ln -s /path/to/ai-workflows/claude-config/skills ~/.claude/skills
```

Restart Claude Code to load the new configuration.

### OpenCode

Symlink the config folders to `~/.opencode/`:

```bash
ln -s /path/to/ai-workflows/opencode-config/command ~/.opencode/command
ln -s /path/to/ai-workflows/opencode-config/agent ~/.opencode/agent
ln -s /path/to/ai-workflows/opencode-config/skill ~/.opencode/skill
```

## Available Commands

| Command | Description |
|---------|-------------|
| `/architect` | Architectural design session with critical analysis |
| `/challenge` | Force deep multi-perspective analysis |
| `/commit` | Commit changes with conventional commit format |
| `/debug` | Systematic debugging session |
| `/docs` | Generate or update documentation |
| `/examples` | Create or update examples |
| `/feature` | Implement a feature with guided checkpoints |
| `/mentor` | Educational mode - explains decisions and teaches |
| `/rapid` | Fast iteration mode - quick fixes |
| `/release` | Automated release workflow |
| `/research` | Research codebase and external docs |
| `/review` | Comprehensive code review |
| `/tests` | Generate, update, or run tests |
| `/verify` | Multi-phase verification pipeline |
| `/create-skill` | Create or update Claude skills with guided workflow |

## Available Agents

| Agent | Purpose |
|-------|---------|
| `smart` | Intelligent orchestrator that chooses the right approach |
| `codebase-explorer` | Finds files and analyzes existing code |
| `researcher` | Fetches and analyzes web content |
| `contrarian` | Challenges assumptions and surfaces alternatives |
| `debugger` | Deep error diagnosis and root cause analysis |
| `documenter` | Writes comprehensive documentation |
| `implementer` | Makes focused code changes to single files |
| `refactorer` | Code refactoring specialist |
| `releaser` | Executes release workflows |
| `security-auditor` | Security vulnerability auditor |
| `test-runner` | Runs tests and analyzes output |
| `tester` | Writes comprehensive test suites |
| `code-reviewer` | Pre-release code review |

## Available Skills

Skills are invocable capabilities that Claude can load when relevant or you can invoke directly with `/skill-name`:

| Skill | Invocation | Description |
|-------|------------|-------------|
| Critical Thinking | `/critical-thinking` | First-principles analysis, assumption surfacing, contrarian evaluation |
| Design Review | `/design-review` | Ousterhout's 15 design principles and 14 code red flags |
| Designing Architecture | `/designing-architecture` | SOLID, DDD, hexagonal architecture, system design patterns |
| Designing Tests | `/designing-tests` | Testing pyramid, TDD/BDD, mocking strategies, coverage planning |
| Skill Authoring | `/skill-authoring` | Anthropic's best practices for writing effective skills |

Claude automatically loads these skills when relevant (e.g., during architecture discussions or code reviews), or you can invoke them directly.
