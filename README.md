# Claude Agent SDK Learning Repository

A structured, hands-on learning program for mastering agent development with the Claude Agent SDK.

## Quick Start

**New here?** Start with [SETUP.md](./SETUP.md) for installation and configuration.

**Ready to learn?** Open [LESSON-PLAN.md](./LESSON-PLAN.md) to begin Session 1.

## Curriculum Overview

- **Total Sessions**: 12
- **Time per Session**: 30 minutes
- **Total Duration**: ~6 hours
- **Schedule**: 3x per week (Mon/Wed/Fri recommended)
- **Level**: Intermediate (requires Claude API familiarity)
- **Focus**: Hands-on automation projects

### What You'll Build

By completing this curriculum, you'll create:
- ✅ TODO comment aggregator
- ✅ Code documentation generator
- ✅ Git commit message creator
- ✅ Security code reviewer
- ✅ Multi-turn research assistant
- ✅ Fact-checking agent with web access
- ✅ Multi-agent code analyzer
- ✅ GitHub automation with MCP
- ✅ Release notes generator
- ✅ Long-running documentation agent
- ✅ Your own custom automation agent

### What You'll Learn

**Phase 1: Foundations** (Sessions 1-4)
- Building agents with built-in tools
- Permission modes and safety
- File operations and git integration
- Read-only agents and security

**Phase 2: Core Skills** (Sessions 5-9)
- Hooks for validation and logging
- Sessions and context management
- Web-enabled agents (search & fetch)
- Subagents and delegation
- MCP integration with external services

**Phase 3: Real Automation** (Sessions 10-12)
- Complete automation workflows
- Long-running, stateful agents
- Production-quality code
- Your capstone project

## Quick Commands Reference

### Installation
```bash
# Claude Code CLI
npm install -g @anthropic-ai/claude-code

# Python SDK
pip install claude-agent-sdk

# TypeScript SDK
npm install @anthropic-ai/claude-agent-sdk

# Set API key
export ANTHROPIC_API_KEY=your-key-here
```

### Basic Agent Template

**Python:**
```python
from claude_agent_sdk import query, ClaudeAgentOptions

async for msg in query(
    prompt="Your task here",
    options=ClaudeAgentOptions(
        allowed_tools=["Read", "Write", "Edit"],
        permission_mode="acceptEdits"
    )
):
    if msg.type == 'assistant':
        print(msg.text)
```

**TypeScript:**
```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const msg of query({
  prompt: "Your task here",
  options: {
    allowedTools: ["Read", "Write", "Edit"],
    permissionMode: "acceptEdits"
  }
})) {
  if (msg.type === 'assistant') {
    console.log(msg.text);
  }
}
```

## Learning Paths

### Option 1: Automated AI Instructor (Recommended)
1. Push this repo to GitHub
2. Configure `PROMPT.md` with your repo URL
3. Set up ChatGPT scheduled tasks for Mon/Wed/Fri
4. Receive lessons automatically

See [SETUP.md](./SETUP.md) for detailed instructions.

### Option 2: Self-Paced
Work through [LESSON-PLAN.md](./LESSON-PLAN.md) at your own speed.

## File Structure

```
├── LESSON-PLAN.md          # Complete 12-session curriculum
├── PROMPT.md               # AI instructor configuration
├── SETUP.md                # Installation & getting started
├── README.md               # This file
├── claude-agent-sdk-learning-materials.md  # Reference docs
└── exercises/              # Hands-on practice
    ├── 01-todo-finder/     # Session 1
    ├── 02-doc-generator/   # Session 2
    ├── ...
    └── 12-capstone/        # Session 12
```

## Progress Tracking

Track your progress through the curriculum:

- [ ] **Phase 1: Foundations**
  - [ ] Session 1: Your First Agent
  - [ ] Session 2: Agents That Take Action
  - [ ] Session 3: Command Execution & Git Integration
  - [ ] Session 4: Permission Control & Safety
- [ ] **Phase 2: Core Skills**
  - [ ] Session 5: Hooks for Advanced Control
  - [ ] Session 6: Context & Sessions
  - [ ] Session 7: Web-Enabled Agents
  - [ ] Session 8: Subagents & Delegation
  - [ ] Session 9: MCP Integration
- [ ] **Phase 3: Real Automation**
  - [ ] Session 10: Building a Complete Automation Agent
  - [ ] Session 11: Long-Running Agent Basics
  - [ ] Session 12: Your Capstone Project

## Prerequisites

- **Node.js 18+** (for Claude Code CLI)
- **Python 3.10+** (Python track) OR **TypeScript/Node 18+** (TS track)
- **Anthropic API key** ([get one here](https://console.anthropic.com/))
- Basic understanding of:
  - LLMs and API interactions
  - Tool calling / function calling concepts
  - Command-line basics
  - Async/await programming

Full setup instructions in [SETUP.md](./SETUP.md).

## Built-in Tools Reference

| Tool | Purpose | Common Use Cases |
|------|---------|------------------|
| **Read** | Read file contents | Analyze code, review docs |
| **Write** | Create new files | Generate reports, create configs |
| **Edit** | Modify existing files | Add docstrings, refactor code |
| **Bash** | Execute commands | Git operations, run tests, build |
| **Glob** | Find files by pattern | Search for `**/*.py`, `src/**/*.ts` |
| **Grep** | Search file contents | Find TODOs, search for functions |
| **WebSearch** | Search the internet | Research, fact-checking |
| **WebFetch** | Fetch web pages | Read docs, scrape data |
| **Task** | Spawn subagents | Delegate complex subtasks |

## Permission Modes

| Mode | Behavior | Use When |
|------|----------|----------|
| `default` | Asks for permission | Production, high-stakes operations |
| `acceptEdits` | Auto-approve edits, ask for commands | File modifications OK |
| `bypassPermissions` | Auto-approve everything | Low-risk automation, learning |

## Resources

### Official
- [Agent SDK Documentation](https://platform.claude.com/docs/en/agent-sdk/overview)
- [Example Agents](https://github.com/anthropics/claude-agent-sdk-demos)
- [Engineering Blog](https://www.anthropic.com/engineering/)
- [MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)

### In This Repo
- [Lesson Plan](./LESSON-PLAN.md) - Full curriculum
- [Setup Guide](./SETUP.md) - Installation & configuration
- [Research Materials](./claude-agent-sdk-learning-materials.md) - Deep dive reference

## Support

- **Setup issues?** See [SETUP.md](./SETUP.md) troubleshooting section
- **Exercise stuck?** Check the exercise's README.md
- **Concept unclear?** Review the checkpoint questions in lessons
- **Want more depth?** See `claude-agent-sdk-learning-materials.md`

## Contributing

Built an interesting agent? Found a better way to teach a concept? Contributions welcome!

## License

This curriculum is for educational purposes. The Claude Agent SDK is governed by Anthropic's [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms).

---

**Ready to start?** Head to [SETUP.md](./SETUP.md) to begin your journey! 🚀
