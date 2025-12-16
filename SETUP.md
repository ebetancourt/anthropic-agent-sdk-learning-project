# Getting Started with Your Claude Agent SDK Learning Program

## What You've Got

This repository contains a complete 12-session curriculum for learning to build agents with the Claude Agent SDK.

**Structure:**
- **LESSON-PLAN.md**: Complete curriculum with all 12 sessions across 3 phases
- **exercises/**: 12 hands-on practice directories (one per session)
- **PROMPT.md**: Instructions for your AI learning assistant
- **README.md**: Quick reference and project overview
- **claude-agent-sdk-learning-materials.md**: Comprehensive research and reference materials

## Prerequisites

### Required Software

**Core Dependencies:**
- **Node.js 18+** - Required for Claude Code CLI
  ```bash
  node --version  # Should be 18.0.0 or higher
  ```

**Choose Your Language:**

**Python Track:**
- **Python 3.10+**
  ```bash
  python --version  # Should be 3.10.0 or higher
  ```

**TypeScript Track:**
- **TypeScript/Node.js 18+** (already covered above)
  ```bash
  npm --version  # Should be 8.0.0 or higher
  ```

### Accounts & API Access

**Required:**
- **Anthropic API account**: https://console.anthropic.com/
- **API key** with appropriate rate limits (you'll use this for all exercises)

**Optional (for Session 9):**
- **GitHub account** and `gh` CLI for MCP integration exercises

### Installation Steps

#### 1. Install Claude Code CLI

Choose your preferred method:

**macOS/Linux/WSL:**
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Homebrew (macOS):**
```bash
brew install --cask claude-code
```

**npm (all platforms):**
```bash
npm install -g @anthropic-ai/claude-code
```

**Verify installation:**
```bash
claude --version
```

#### 2. Install the Agent SDK

**Python:**
```bash
pip install claude-agent-sdk
```

**TypeScript:**
```bash
npm install @anthropic-ai/claude-agent-sdk
```

**Optional: Install uv (Python) for faster package management:**
```bash
# macOS/Linux:
curl -LsSf https://astral.sh/uv/install.sh | sh

# Or with pip:
pip install uv
```

#### 3. Set Your API Key

```bash
export ANTHROPIC_API_KEY=your-api-key-here
```

**Make it permanent:**

**Bash (~/.bashrc or ~/.bash_profile):**
```bash
echo 'export ANTHROPIC_API_KEY=your-api-key-here' >> ~/.bashrc
source ~/.bashrc
```

**Zsh (~/.zshrc):**
```bash
echo 'export ANTHROPIC_API_KEY=your-api-key-here' >> ~/.zshrc
source ~/.zshrc
```

**Fish (~/.config/fish/config.fish):**
```fish
echo 'set -x ANTHROPIC_API_KEY your-api-key-here' >> ~/.config/fish/config.fish
source ~/.config/fish/config.fish
```

**Verify it's set:**
```bash
echo $ANTHROPIC_API_KEY
```

#### 4. Verify Everything Works

Create a test file `test_agent.py` (or `testAgent.ts`):

**Python:**
```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions

async def main():
    async for message in query(
        prompt="Say hello and confirm the Agent SDK is working!",
        options=ClaudeAgentOptions(allowed_tools=[], permission_mode="bypassPermissions")
    ):
        if hasattr(message, 'type') and message.type == 'assistant':
            print(message.text if hasattr(message, 'text') else message)

asyncio.run(main())
```

**TypeScript:**
```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Say hello and confirm the Agent SDK is working!",
  options: { allowedTools: [], permissionMode: "bypassPermissions" }
})) {
  if (message.type === 'assistant') {
    console.log(message.text || message);
  }
}
```

**Run it:**
```bash
# Python:
python test_agent.py

# TypeScript:
npx tsx test_agent.ts
```

**Expected output:**
```
Hello! The Claude Agent SDK is working perfectly. You're all set to start building agents!
```

If you see this, you're ready to begin! 🎉

## Starting Your Daily Lessons

You have two options for learning:

### Option 1: Automated AI Lessons (Recommended)

Get lessons delivered automatically three times per week (Mon/Wed/Fri).

#### Steps:

**1. Create a GitHub repository for this project**
```bash
# Initialize git if not already done
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial Claude Agent SDK curriculum setup"

# Create GitHub repo and push
# Visit https://github.com/new to create a repository
# Then:
git remote add origin https://github.com/your-username/claude-agent-sdk-learning.git
git branch -M main
git push -u origin main
```

**2. Configure the AI agent**
- Open `PROMPT.md`
- Find the line: `**Repository URL**: [INSERT YOUR GITHUB REPO URL HERE]`
- Replace with your actual repository URL:
  ```markdown
  **Repository URL**: `https://github.com/your-username/claude-agent-sdk-learning`
  ```
- Commit this change:
  ```bash
  git add PROMPT.md
  git commit -m "Configure repository URL for AI instructor"
  git push
  ```

**3. Set up ChatGPT scheduled tasks**
- Go to [ChatGPT](https://chat.openai.com)
- Start a new chat
- Copy the **entire** `PROMPT.md` content
- Paste it into ChatGPT
- ChatGPT will offer to set up a recurring task
- Schedule for: **Every Monday, Wednesday, and Friday** (or your chosen days)
- Confirm the schedule

**4. Receive your first lesson**
- The AI will check your repo on the first scheduled day
- It will deliver Session 1 automatically
- Complete the exercise and commit your changes:
  ```bash
  git add .
  git commit -m "Completed Session 1: Your First Agent"
  git push
  ```
- The AI will deliver Session 2 on the next scheduled day!

### Option 2: Self-Paced Learning

Open `LESSON-PLAN.md` and work through sessions at your own pace. Each session includes:
- Concept overview
- Pre-session reading
- Hands-on exercise (20 min)
- Checkpoint question
- Key takeaways

**Recommended pace**: 3 sessions per week (Mon/Wed/Fri) to match the designed schedule.

## After Each Lesson

**Commit your progress:**
```bash
# Add your work
git add .

# Commit with a descriptive message
git commit -m "Completed Session X: [Topic Name]"

# Push to GitHub (if using automated lessons)
git push
```

This allows:
- Your AI instructor to track progress and deliver the next lesson
- You to review your learning journey
- A backup of all your practice code

## Project Structure

```
agent-sdk/
├── LESSON-PLAN.md                      # Complete 12-session curriculum
├── PROMPT.md                           # AI instructor instructions
├── SETUP.md                            # This file
├── README.md                           # Project overview
├── claude-agent-sdk-learning-materials.md  # Reference materials
├── exercises/
│   ├── 01-todo-finder/                 # Session 1: Your First Agent
│   │   └── README.md
│   ├── 02-doc-generator/               # Session 2: Agents That Take Action
│   ├── 03-git-commit-helper/           # Session 3: Command Execution & Git
│   ├── 04-safe-reviewer/               # Session 4: Permission Control
│   ├── 05-audited-agent/               # Session 5: Hooks
│   ├── 06-research-assistant/          # Session 6: Context & Sessions
│   │   └── README.md
│   ├── 07-fact-checker/                # Session 7: Web-Enabled Agents
│   ├── 08-code-analyzer/               # Session 8: Subagents
│   ├── 09-github-agent/                # Session 9: MCP Integration
│   ├── 10-release-notes/               # Session 10: Complete Automation
│   ├── 11-progressive-documenter/      # Session 11: Long-Running Agents
│   └── 12-capstone/                    # Session 12: Your Capstone Project
│       └── README.md
└── .gitignore                          # Git ignore patterns
```

## Curriculum Overview

### Phase 1: Foundations (Sessions 1-4)
Master the basics of building agents.

- **Session 1**: Your First Agent - Build a TODO finder
- **Session 2**: Agents That Take Action - Generate documentation
- **Session 3**: Command Execution & Git - Automate commit messages
- **Session 4**: Permission Control & Safety - Build safe code reviewers

### Phase 2: Core Skills (Sessions 5-9)
Learn advanced features.

- **Session 5**: Hooks for Advanced Control - Add validation and logging
- **Session 6**: Context & Sessions - Multi-turn conversations
- **Session 7**: Web-Enabled Agents - Fact-checking with web access
- **Session 8**: Subagents & Delegation - Multi-agent workflows
- **Session 9**: MCP Integration - Connect to GitHub and other services

### Phase 3: Real Automation (Sessions 10-12)
Build production-quality agents.

- **Session 10**: Building a Complete Automation Agent - Release notes generator
- **Session 11**: Long-Running Agent Basics - Progressive documentation
- **Session 12**: Your Capstone Project - Build your own automation

**Total time**: ~6 hours (30 min × 12 sessions)
**Schedule**: 4 weeks at Mon/Wed/Fri pace

## Troubleshooting

### Common Issues

**"ANTHROPIC_API_KEY not set"**
```bash
# Verify it's set
echo $ANTHROPIC_API_KEY

# If empty, set it
export ANTHROPIC_API_KEY=your-key-here

# Make it permanent (add to ~/.bashrc or ~/.zshrc)
```

**"Claude Code CLI not found"**
```bash
# Reinstall
npm install -g @anthropic-ai/claude-code

# Or use alternate method
curl -fsSL https://claude.ai/install.sh | bash
```

**"Cannot import claude_agent_sdk"**
```bash
# Python: Reinstall
pip install --upgrade claude-agent-sdk

# Verify
pip show claude-agent-sdk
```

**"Cannot find module '@anthropic-ai/claude-agent-sdk'"**
```bash
# TypeScript: Reinstall
npm install @anthropic-ai/claude-agent-sdk

# Verify
npm list @anthropic-ai/claude-agent-sdk
```

**Agent asks for permission constantly**
- Add `permission_mode="bypassPermissions"` or `"acceptEdits"` to your options
- See Session 4 for details on permission modes

**GitHub MCP not working (Session 9)**
```bash
# Install GitHub CLI
brew install gh  # macOS
# Or see: https://github.com/cli/cli#installation

# Authenticate
gh auth login
```

## Getting Help

- **Stuck on an exercise?** Check the exercise's README.md for detailed instructions
- **Confused about a concept?** Review the checkpoint question - if you can't answer it, revisit the materials
- **Want to dive deeper?** Check `claude-agent-sdk-learning-materials.md` for comprehensive references
- **AI agent not working?** Verify your repository URL is correct in PROMPT.md
- **Technical issues?** Consult the official docs: https://platform.claude.com/docs/en/agent-sdk/overview

## Tips for Success

1. **Commit frequently** - Track your progress and create a learning journal
2. **Do the exercises** - Reading alone won't build the skills; hands-on practice is essential
3. **Take breaks** - 30-minute sessions are designed to maintain focus
4. **Experiment** - Try variations on the exercises to deepen understanding
5. **Ask questions** - Use your AI instructor (if using automated lessons) to clarify concepts
6. **Build real projects** - The best learning comes from solving problems you actually have

## What You'll Learn

By the end of this curriculum, you'll be able to:
- ✅ Build agents with built-in tools (Read, Write, Edit, Bash, Grep, Glob)
- ✅ Configure permissions and safety controls
- ✅ Use hooks for custom validation and logging
- ✅ Manage context with sessions for multi-turn workflows
- ✅ Integrate web access and external services via MCP
- ✅ Delegate work with subagents for complex tasks
- ✅ Build long-running, stateful agents that work across multiple sessions
- ✅ Create production-quality automation for real-world problems

## Next Steps

1. ✅ Complete the prerequisite setup above
2. ✅ Verify your installation with the test agent
3. ✅ Choose your learning path (automated or self-paced)
4. ✅ Start Session 1 and build your first agent!

## Additional Resources

- **Official Documentation**: https://platform.claude.com/docs/en/agent-sdk/overview
- **Example Agents**: https://github.com/anthropics/claude-agent-sdk-demos
- **Engineering Blog**: https://www.anthropic.com/engineering/
- **MCP Servers**: https://github.com/punkpeye/awesome-mcp-servers
- **Community**: Join discussions and share your agents

---

**Ready to begin?** Head to Session 1 in LESSON-PLAN.md or wait for your AI instructor's first lesson!

Happy learning! 🚀
