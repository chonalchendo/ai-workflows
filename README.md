# AI Workflows

General-purpose AI assistant commands, agents, and skills for Claude Code and OpenCode.

## Structure

```
ai-workflows/
├── claude-config/           # Claude Code configuration
│   ├── commands/            # /cw:* commands (e.g., /cw:architect)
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

Commands, agents, and skills are symlinked to `~/.claude/`:

```bash
# Commands available as /cw:*
mkdir -p ~/.claude/commands
ln -sf ~/Development/ai-workflows/claude-config/commands ~/.claude/commands/cw

# Agents available globally
ln -sf ~/Development/ai-workflows/claude-config/agents ~/.claude/agents

# Skills available as /skill-name
mkdir -p ~/.claude/skills
for skill in critical-thinking design-review designing-architecture designing-tests; do
  ln -sf ~/Development/ai-workflows/claude-config/skills/$skill ~/.claude/skills/$skill
done
```

### OpenCode

Copy or symlink to your project's `.opencode/` directory as needed.

## Available Commands

| Command | Description |
|---------|-------------|
| `/cw:architect` | Architectural design session with critical analysis |
| `/cw:challenge` | Force deep multi-perspective analysis |
| `/cw:commit` | Commit changes with conventional commit format |
| `/cw:debug` | Systematic debugging session |
| `/cw:docs` | Generate or update documentation |
| `/cw:examples` | Create or update examples |
| `/cw:feature` | Implement a feature with guided checkpoints |
| `/cw:mentor` | Educational mode - explains decisions and teaches |
| `/cw:rapid` | Fast iteration mode - quick fixes |
| `/cw:release` | Automated release workflow |
| `/cw:research` | Research codebase and external docs |
| `/cw:review` | Comprehensive code review |
| `/cw:tests` | Generate, update, or run tests |
| `/cw:verify` | Multi-phase verification pipeline |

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

Claude automatically loads these skills when relevant (e.g., during architecture discussions or code reviews), or you can invoke them directly.
