# Claude Agent SDK Learning Materials Research

## Executive Summary

The Claude Agent SDK is a production-ready framework for building autonomous AI agents that can read files, execute commands, edit code, search the web, and integrate with external systems through the Model Context Protocol. Built on the same agent harness that powers Claude Code, the SDK provides a complete toolkit for developers transitioning from basic API usage to building sophisticated, long-running agents.

**Target Learner Profile:**
- Has familiarity with Claude API and tool calling concepts
- Prefers hands-on, project-based learning
- Available for 30-minute focused sessions, 3x per week (Mon/Wed/Fri)
- Goal: Build specific automation projects

**Learning Journey Overview:**
- **Minimum viable competency**: 6-8 hours (12-16 sessions)
- **Comfortable proficiency**: 15-20 hours (30-40 sessions)
- **Advanced mastery**: 40+ hours (80+ sessions)

**Scope**: The SDK supports both TypeScript and Python, works with Claude Sonnet 4.5 and Opus 4.5, and can be deployed anywhere from local development to production cloud environments.

---

## Prerequisites

### Software Requirements

**Core Dependencies:**
- **Node.js 18+** (required for Claude Code CLI)
- **Python 3.10+** (for Python SDK) OR **TypeScript/Node.js 18+** (for TypeScript SDK)
- **Claude Code CLI**: `npm install -g @anthropic-ai/claude-code`

**Package Managers (Optional but Recommended):**
- **uv** (Python) - Fast package manager with automatic virtual environment handling
- **Bun** (TypeScript) - Alternative to Node.js with better performance

### Accounts & API Access

**Required:**
- **Anthropic API account** (https://console.anthropic.com/)
- **API key** with appropriate rate limits

**Alternative Authentication Options:**
- Amazon Bedrock (set `CLAUDE_CODE_USE_BEDROCK=1`)
- Google Vertex AI (set `CLAUDE_CODE_USE_VERTEX=1`)
- Microsoft Azure AI Foundry (set `CLAUDE_CODE_USE_FOUNDRY=1`)

### Prior Knowledge Needed

**Essential:**
- Basic understanding of LLMs and API interactions
- Familiarity with tool calling/function calling concepts
- Command-line comfort (bash/terminal)
- Basic async programming (async/await patterns)

**Helpful but not required:**
- Git workflows and version control
- Docker/containerization concepts
- RESTful API design
- JSON/YAML configuration

### Environment Setup Time

- **Initial setup**: 15-30 minutes
- **First working agent**: Additional 15-30 minutes
- **Total onboarding**: ~1 hour

---

## Concept Hierarchy

### Foundation (Must-Learn-First)

**Week 1-2: Core Fundamentals (6-8 sessions)**

1. **The `query()` function**
   - The primary entry point for creating agents
   - Returns an async iterator for streaming messages
   - Configuration via `options` parameter
   - Understanding the agent loop lifecycle

2. **Built-in tools**
   - **Read**: Reading files in the working directory
   - **Glob**: Finding files by pattern (`**/*.ts`, `src/**/*.py`)
   - **Grep**: Searching file contents with regex
   - **Edit**: Making precise edits to existing files
   - **Write**: Creating new files
   - **Bash**: Running terminal commands, scripts, git operations
   - Understanding when to use which tool

3. **Message types and streaming**
   - `AssistantMessage`: Claude's reasoning and tool calls
   - `SystemMessage`: Initialization and session information
   - `ResultMessage`: Final outcomes (success/error)
   - Filtering messages for display vs. debugging
   - Difference between streaming and single-turn modes

4. **Basic permissions**
   - `allowedTools`: Restricting tool access
   - `permissionMode`: Understanding `default`, `acceptEdits`, and `bypassPermissions`
   - Security implications of different modes

5. **Working directory context**
   - How agents see the filesystem
   - Setting the working directory
   - File path resolution

### Core Skills (Essential)

**Week 3-5: Building Production Agents (8-12 sessions)**

1. **Permission system in depth**
   - `canUseTool` callback for dynamic approval
   - Permission modes and when to use each
   - Permission flow diagram: PreHook → Deny → Allow → Ask → Mode → Callback
   - Combining hooks with permission modes
   - Static permission rules via `settings.json`

2. **Hooks for lifecycle control**
   - **PreToolUse**: Validate before execution, block dangerous operations
   - **PostToolUse**: Log results, audit changes
   - **SessionStart/SessionEnd**: Initialize and cleanup
   - **Stop**: Final processing before shutdown
   - **UserPromptSubmit**: Validate user input
   - Implementing safety hooks (e.g., blocking `rm -rf`, requiring confirmation for `git push`)
   - Building audit logs with hooks

3. **Session management**
   - Capturing session IDs from init messages
   - Resuming sessions to maintain context
   - Forking vs. continuing sessions
   - When to use multi-turn conversations
   - Managing conversation history and context limits

4. **System prompts and configuration**
   - Customizing agent behavior with `systemPrompt`
   - Using CLAUDE.md for project-specific instructions
   - Best practices for prompt engineering in agents
   - Balancing specificity vs. flexibility

5. **Error handling and robustness**
   - Handling tool execution failures
   - Understanding `error_during_execution` results
   - Retry patterns and recovery strategies
   - Graceful degradation

### Intermediate Topics

**Week 6-10: Advanced Features (12-16 sessions)**

1. **Subagents and delegation**
   - Benefits: context isolation, parallelization, specialized instructions
   - Programmatic definition via `agents` parameter
   - Filesystem-based definition (`.claude/agents/*.md`)
   - When to use subagents vs. single agent
   - Orchestration patterns: sequential, parallel, conditional
   - Tool restrictions for subagents
   - Model selection per subagent

2. **Model Context Protocol (MCP)**
   - What MCP is and why it exists
   - Configuring MCP servers via `.mcp.json`
   - Transport types: stdio, HTTP/SSE, SDK
   - Popular MCP servers:
     - Filesystem access
     - Database integration (PostgreSQL, MongoDB, SQLite)
     - Browser automation (Playwright, Puppeteer)
     - Cloud platforms (AWS, Azure, GCP)
     - Development tools (GitHub, GitLab, Jira)
   - Resource management (listing and reading resources)
   - Authentication patterns
   - Error handling and connection failures

3. **Project configuration and settings**
   - Using `settingSources` to enable project-level config
   - Skills (`.claude/skills/*.md`)
   - Slash commands (`.claude/commands/*.md`)
   - Shared team configurations via version control
   - Settings inheritance (project vs. user vs. global)

4. **Context management strategies**
   - Agentic search: Intelligent navigation using bash/grep/tail
   - Semantic search: Vector embeddings for speed
   - When to use each approach
   - Compaction: Automatic conversation summarization
   - Keeping context focused and relevant

5. **Testing and validation**
   - Test-Driven Development (TDD) with agents
   - Using hooks for validation
   - Building representative test sets
   - Evaluating agent performance
   - Debugging agent behavior

### Advanced Topics

**Week 11+: Production and Optimization (20+ sessions)**

1. **Long-running agents**
   - Initializer agents vs. coding agents
   - Feature-list frameworks for tracking progress
   - Incremental focus (one feature per session)
   - Environmental continuity via git commits
   - Verification protocols and end-to-end testing
   - Managing agent handoffs

2. **Security and production deployment**
   - Defense in depth principles
   - Isolation technologies: sandbox runtime, containers, gVisor, VMs
   - Network controls and credential management
   - The proxy pattern for credential injection
   - Filesystem restrictions (read-only mounts, tmpfs)
   - Docker security hardening
   - Understanding prompt injection risks
   - Built-in security features (permissions, static analysis, sandbox mode)

3. **Hosting and infrastructure**
   - Container-based sandboxing requirements
   - System resource requirements (1GiB RAM, 5GiB disk, 1 CPU)
   - Deployment patterns:
     - Ephemeral sessions (one-off tasks)
     - Long-running sessions (continuous monitoring)
     - Hybrid sessions (resume with state)
     - Single containers with multiple processes
   - Sandbox provider options (Cloudflare, Modal, E2B, Fly)
   - Health monitoring and performance tracking
   - Cost optimization

4. **Multi-agent architectures**
   - Orchestrator pattern: one coordinator, specialized subagents
   - Pipeline patterns for deterministic workflows
   - Parallel execution for independent tasks
   - State management across agents
   - Preventing agent conflicts (file overwrites, resource contention)
   - Real-world examples: documentation workflows, code review systems

5. **Advanced optimization**
   - Token usage optimization (37% reduction via context management)
   - Tool chaining to eliminate inference passes
   - Dynamic tool discovery vs. loading all tools upfront
   - Prompt caching for repeated operations
   - Performance profiling and bottleneck identification
   - Cost tracking and budgeting

6. **Custom tools and MCP server development**
   - Building SDK MCP servers (in-process)
   - Implementing custom tool interfaces
   - Tool search and dynamic discovery
   - Exposing resources via MCP

---

## Resource Library

### Official Documentation

- **[Agent SDK Overview](https://platform.claude.com/docs/en/agent-sdk/overview)** - Comprehensive introduction to capabilities, features, and core concepts. Essential starting point.

- **[Agent SDK Quickstart](https://platform.claude.com/docs/en/agent-sdk/quickstart)** - Step-by-step tutorial building a bug-fixing agent. Your first hands-on experience.

- **[TypeScript SDK Reference](https://platform.claude.com/docs/en/agent-sdk/typescript)** - Complete API documentation for TypeScript developers.

- **[Python SDK Reference](https://platform.claude.com/docs/en/agent-sdk/python)** - Complete API documentation for Python developers.

- **[Subagents Documentation](https://platform.claude.com/docs/en/agent-sdk/subagents)** - Detailed guide on multi-agent orchestration, delegation patterns, and specialized instructions.

- **[MCP Integration Guide](https://platform.claude.com/docs/en/agent-sdk/mcp)** - Connecting to external systems via Model Context Protocol.

- **[Sessions Documentation](https://platform.claude.com/docs/en/agent-sdk/sessions)** - Managing conversation state, resuming sessions, and forking conversations.

- **[Permissions Guide](https://platform.claude.com/docs/en/agent-sdk/permissions)** - Permission modes, canUseTool callback, hooks, and security controls.

- **[Secure Deployment Guide](https://platform.claude.com/docs/en/agent-sdk/secure-deployment)** - Security best practices, isolation technologies, credential management, and production hardening.

- **[Hosting Guide](https://platform.claude.com/docs/en/agent-sdk/hosting)** - Deployment patterns, container requirements, and infrastructure considerations.

- **[Claude Code Tools Reference](https://docs.anthropic.com/en/docs/claude-code/cli-reference#tools-available-to-claude)** - Complete list of built-in tools and their capabilities.

- **[Claude Code Hooks Documentation](https://docs.anthropic.com/en/docs/claude-code/hooks)** - Detailed hook types, execution points, and examples.

### Official Articles & Engineering Blog

- **[Building Agents with the Claude Agent SDK](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk)** - Core design philosophy, agent loop architecture, context management approaches, and real-world use cases. Essential reading.

- **[Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)** - Two-part solution (initializer + coding agents), feature-list frameworks, incremental focus strategies. Critical for complex projects.

- **[Claude Code Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices)** - Setup optimization, tool enhancement, effective workflows (Explore → Plan → Code → Commit), TDD patterns, visual iteration, multi-Claude workflows. Packed with practical wisdom.

- **[Claude Code Sandboxing Blog Post](https://www.anthropic.com/engineering/claude-code-sandboxing)** - Unix socket architecture, network isolation, and security patterns.

### Third-Party Tutorials

- **[Claude Agent SDK Tutorial - DataCamp](https://www.datacamp.com/tutorial/how-to-use-claude-agent-sdk)** - Builds three projects from one-shot to custom-tool agents, exploring Claude 4.5 capabilities.

- **[Getting Started with Claude Agent SDK - KDnuggets](https://www.kdnuggets.com/getting-started-with-the-claude-agent-sdk)** - Hands-on tutorial with multi-tool CLI, demonstrates tool registration, context management, and agent loop orchestration.

- **[How to Use Claude Agent SDK - Skywork AI](https://skywork.ai/blog/how-to-use-claude-agent-sdk-step-by-step-ai-agent-tutorial/)** - Step-by-step guide covering safe tool use, memory, Files API, MCP integration, and permissions.

- **[Claude Agent SDK Best Practices - Skywork AI](https://skywork.ai/blog/claude-agent-sdk-best-practices-ai-agents-2025/)** - Production best practices, common mistakes, versioning, validation, and safety hooks.

- **[Claude Agent Skills Deep Dive](https://leehanchung.github.io/blogs/2025/10/26/claude-skills-deep-dive/)** - First principles exploration of agent skills, architectural patterns, and advanced techniques.

- **[Building Agents with Claude Code's SDK - PromptLayer](https://blog.promptlayer.com/building-agents-with-claude-codes-sdk/)** - Practical walkthrough with examples and integration patterns.

- **[Practical Guide to Python Claude Code SDK - eesel AI](https://www.eesel.ai/blog/python-claude-code-sdk)** - Python-specific guide with real-world examples and patterns.

### MCP Resources

- **[Model Context Protocol - Official GitHub](https://github.com/modelcontextprotocol/servers)** - Reference implementations, official servers, and MCP specification.

- **[MCP Registry](https://github.com/punkpeye/awesome-mcp-servers)** - Curated list of community-built MCP servers across all categories.

- **[Model Context Protocol Examples](https://modelcontextprotocol.io/examples)** - Example server implementations and usage patterns.

- **[Setting up Claude Filesystem MCP - Medium](https://medium.com/@richardhightower/setting-up-claude-filesystem-mcp-80e48a1d3def)** - Detailed tutorial on filesystem MCP server configuration.

- **[MCP Quickstart Guide](https://modelcontextprotocol.info/docs/quickstart/user/)** - 5-minute setup guide for first MCP experience.

**Popular MCP Servers by Category:**

*Cloud & Infrastructure:*
- AWS, Azure, Google Cloud Platform
- Cloudflare (edge orchestration)

*Databases:*
- PostgreSQL, MongoDB, SQLite
- ClickHouse, Pinecone, Astra DB
- Supabase

*Development Tools:*
- GitHub, GitLab
- Jira, Confluence
- Puppeteer, Playwright (browser automation)
- Semgrep (code security)

*Communication:*
- Slack
- Google Drive

*Reference Servers:*
- Everything (test server)
- Fetch (web content)
- Filesystem (secure file operations)
- Git (repository manipulation)
- Memory (knowledge graph)

### Example Projects

- **[Claude Agent SDK Demos - Official GitHub](https://github.com/anthropics/claude-agent-sdk-demos)** - 6 demonstration applications:
  - **Hello World**: Foundational getting-started example
  - **Hello World v2**: Enhanced with modern SDK patterns
  - **Simple Chat App**: Interactive conversational AI
  - **Excel Demo**: Spreadsheet manipulation and data processing
  - **Email Agent**: IMAP email assistant with agentic capabilities
  - **Research Agent**: Multi-agent system with parallel subagents, web search, report synthesis

- **[Multi-Agent Observability System](https://github.com/disler/claude-code-hooks-multi-agent-observability)** - Real-time monitoring for Claude agents through hook event tracking, validation scripts, manual testing.

- **[Intelligent Automation Repository](https://github.com/wshobson/agents)** - 91 specialized AI agents, 15 workflow orchestrators, 47 skills, 45 development tools organized into 65 plugins.

### Community Resources

- **[Claude Help Center](https://support.claude.com/en/)** - Official support with AI bot (Fin) for troubleshooting
- **[Anthropic Discord](https://discord.com/invite/anthropic)** - Community for developers to share ideas and exchange tips (mentioned in API support documentation)
- **[Claude GitHub Discussions](https://github.com/anthropics/claude-agent-sdk-python/issues)** - Python SDK issues and discussions
- **[Claude GitHub Discussions](https://github.com/anthropics/claude-agent-sdk-typescript/issues)** - TypeScript SDK issues and discussions
- **[ClaudeLog](https://claudelog.com/)** - Community-maintained docs, guides, tutorials, and best practices

### Video Resources

Note: As of December 2025, there are limited dedicated YouTube tutorials specifically for the Claude Agent SDK (which was recently renamed from Claude Code SDK). Most video content covers:
- General Claude API usage
- Claude Code CLI demonstrations
- Agent framework comparisons

Recommended search terms for finding emerging content:
- "Claude Agent SDK tutorial"
- "Claude Code SDK examples"
- "Building agents with Claude"
- "Anthropic agent development"

### Additional Learning Resources

- **[Anthropic Academy](https://www.anthropic.com/learn/build-with-claude)** - Official learning platform for building with Claude
- **[Tool Use Guide](https://www.anthropic.com/engineering/advanced-tool-use)** - Advanced tool use patterns and optimization techniques
- **[OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)** - Security considerations for AI applications
- **[Docker Security Best Practices](https://docs.docker.com/engine/security/)** - Container hardening for production deployments

---

## Learning Sequence (Recommended Order)

### Phase 1: Foundation (Weeks 1-2, Sessions 1-8)

**Goal**: Build working agents with basic tools and understand core concepts

**Session 1: Environment Setup**
- Install Claude Code CLI and SDK
- Set up API authentication
- Create first "Hello World" agent
- Understand the query() function

**Sessions 2-3: Basic Tool Usage**
- Build agents using Read, Glob, Grep
- Create a TODO finder agent
- Create a code documentation analyzer
- Understand when to use which tool

**Sessions 4-5: File Operations**
- Add Edit and Write tools
- Build a bug-fixing agent (following quickstart)
- Build a code formatter agent
- Understand file modification workflows

**Sessions 6-7: Bash Integration**
- Enable Bash tool safely
- Build a git commit message generator
- Build a test runner agent
- Understand command execution patterns

**Session 8: Streaming and Messages**
- Understand message types in depth
- Build a progress-tracking agent
- Implement message filtering
- Review Phase 1 learnings

**Estimated time commitment**: 4-6 hours total (30-45 min per session)

### Phase 2: Core Production Skills (Weeks 3-5, Sessions 9-20)

**Goal**: Master permissions, hooks, sessions, and production-ready patterns

**Sessions 9-10: Permission System**
- Implement canUseTool callback
- Build an approval-required agent
- Understand permission modes
- Practice with acceptEdits vs. default modes

**Sessions 11-13: Hooks Implementation**
- Build PreToolUse validation hooks
- Build PostToolUse audit logging
- Create safety hooks (block dangerous commands)
- Implement git commit hooks

**Sessions 14-15: Session Management**
- Build a multi-turn conversation agent
- Implement session resumption
- Practice forking sessions
- Build a stateful assistant

**Sessions 16-17: System Prompts and Configuration**
- Create project-specific CLAUDE.md files
- Customize agent behavior with system prompts
- Build a style-enforcing code reviewer
- Practice prompt engineering patterns

**Sessions 18-20: Error Handling and Robustness**
- Implement retry logic
- Build graceful degradation patterns
- Handle tool execution failures
- Create comprehensive error reporting
- Phase 2 review and integration project

**Estimated time commitment**: 6-9 hours total (30-45 min per session)

### Phase 3: Intermediate Features (Weeks 6-10, Sessions 21-36)

**Goal**: Multi-agent orchestration, MCP integration, and advanced context management

**Sessions 21-24: Subagents**
- Build a code review system with specialized subagents
- Implement orchestrator pattern
- Practice parallel subagent execution
- Create sequential pipeline workflows

**Sessions 25-28: MCP Integration**
- Set up filesystem MCP server
- Integrate Playwright for browser automation
- Connect to a database via MCP
- Build a web scraping + analysis agent

**Sessions 29-31: Project Configuration**
- Create reusable Skills
- Build custom Slash commands
- Set up team-shared configurations
- Practice version control for agent configs

**Sessions 32-34: Context Management**
- Implement agentic search patterns
- Practice context compaction
- Build a large codebase analyzer
- Optimize for token usage

**Sessions 35-36: Testing and Validation**
- Build TDD workflow agents
- Create test harnesses
- Implement validation hooks
- Phase 3 integration project

**Estimated time commitment**: 8-12 hours total (30-45 min per session)

### Phase 4: Advanced Mastery (Weeks 11+, Sessions 37+)

**Goal**: Production deployment, optimization, and complex multi-agent systems

**Sessions 37-42: Long-Running Agents**
- Build an initializer agent
- Implement feature-list framework
- Create incremental coding agents
- Build end-to-end verification systems
- Practice agent handoff patterns
- Complete a multi-session project

**Sessions 43-48: Security and Production Deployment**
- Containerize agents with Docker
- Implement credential proxy pattern
- Practice filesystem restrictions
- Build hardened production configurations
- Deploy to cloud sandbox provider
- Monitor and debug production agents

**Sessions 49-54: Multi-Agent Architectures**
- Build 7-agent documentation workflow
- Create parallel research system
- Implement state management across agents
- Build content creation pipeline
- Practice resource conflict prevention
- Optimize orchestration patterns

**Sessions 55-60: Advanced Optimization**
- Profile token usage and optimize
- Implement dynamic tool discovery
- Build custom MCP servers
- Create tool chaining systems
- Practice prompt caching
- Build cost-tracking dashboards

**Sessions 61+: Mastery Projects**
- Build production-ready autonomous agents
- Contribute to open-source MCP servers
- Create reusable agent frameworks
- Share learnings with community

**Estimated time commitment**: 20+ hours total (30-45 min per session)

---

## Hands-On Project Ideas

### Beginner Projects (Sessions 1-8)

**1. TODO Comment Aggregator** (Session 2-3)
- **Concepts**: Read, Glob, Grep tools, basic filtering
- **Goal**: Find all TODO/FIXME comments and create a summary
- **Time**: 30 minutes
- **Deliverable**: Markdown file with categorized TODOs

**2. Code Documentation Checker** (Session 3)
- **Concepts**: Read, Grep, pattern matching
- **Goal**: Find functions without docstrings
- **Time**: 30 minutes
- **Deliverable**: Report of undocumented code

**3. Bug Fixer Agent** (Session 4-5)
- **Concepts**: Read, Edit, analysis and modification
- **Goal**: Find and fix simple bugs (division by zero, null checks)
- **Time**: 45 minutes
- **Deliverable**: Fixed code files with proper error handling

**4. Git Commit Message Generator** (Session 6)
- **Concepts**: Bash, git integration, file reading
- **Goal**: Analyze staged changes and generate conventional commits
- **Time**: 30 minutes
- **Deliverable**: Properly formatted git commit messages

**5. Test Runner Agent** (Session 7)
- **Concepts**: Bash, error handling, result parsing
- **Goal**: Run tests and report failures with context
- **Time**: 30 minutes
- **Deliverable**: Test results summary with failure details

**6. Code Style Enforcer** (Session 8)
- **Concepts**: Read, Edit, style rules
- **Goal**: Apply consistent formatting and style
- **Time**: 30 minutes
- **Deliverable**: Reformatted code following guidelines

### Intermediate Projects (Sessions 9-20)

**7. Pull Request Reviewer** (Session 11-13)
- **Concepts**: Hooks, permissions, git, multi-file analysis
- **Goal**: Review PRs for style, security, and best practices
- **Time**: 45 minutes
- **Deliverable**: Review comments with approval/rejection

**8. Dependency Updater** (Session 14-15)
- **Concepts**: Sessions, package.json/requirements.txt, testing
- **Goal**: Update dependencies, run tests, create PR if passing
- **Time**: 45 minutes
- **Deliverable**: Updated dependency files with test verification

**9. API Documentation Generator** (Session 16-17)
- **Concepts**: System prompts, Read, Write, code analysis
- **Goal**: Generate OpenAPI/GraphQL docs from code
- **Time**: 45 minutes
- **Deliverable**: API documentation in standard format

**10. Refactoring Agent** (Session 18-19)
- **Concepts**: Edit, error handling, testing, verification
- **Goal**: Refactor code while maintaining functionality
- **Time**: 60 minutes
- **Deliverable**: Refactored code with passing tests

**11. Database Migration Generator** (Session 20)
- **Concepts**: Analysis, code generation, validation
- **Goal**: Generate migration scripts from schema changes
- **Time**: 45 minutes
- **Deliverable**: Migration files with rollback support

### Advanced Beginner Projects (Sessions 21-36)

**12. Multi-Agent Code Review System** (Session 21-24)
- **Concepts**: Subagents, orchestration, specialized analysis
- **Goal**: Style checker + security scanner + test coverage agents
- **Time**: 60 minutes
- **Deliverable**: Comprehensive code review report

**13. Web Scraping Research Agent** (Session 25-28)
- **Concepts**: MCP (Playwright), web interaction, data extraction
- **Goal**: Scrape multiple sites and synthesize findings
- **Time**: 60 minutes
- **Deliverable**: Research report with citations

**14. Email Triage Assistant** (Session 25-28)
- **Concepts**: MCP (IMAP), categorization, automation
- **Goal**: Categorize emails and draft responses
- **Time**: 60 minutes
- **Deliverable**: Categorized inbox with draft replies

**15. Codebase Onboarding Guide Generator** (Session 29-31)
- **Concepts**: Skills, context management, large codebases
- **Goal**: Analyze architecture and create onboarding docs
- **Time**: 60 minutes
- **Deliverable**: Developer onboarding guide

**16. Continuous Integration Agent** (Session 32-34)
- **Concepts**: Bash, testing, hooks, error recovery
- **Goal**: Run tests, lint, build, and report results
- **Time**: 45 minutes
- **Deliverable**: CI pipeline with failure notifications

**17. Issue Tracker Agent** (Session 35-36)
- **Concepts**: MCP (GitHub/Jira), state management, automation
- **Goal**: Automatically triage and label issues
- **Time**: 60 minutes
- **Deliverable**: Organized issue backlog with labels

### Expert Projects (Sessions 37+)

**18. Documentation Pipeline System** (Session 37-42)
- **Concepts**: Multi-agent orchestration, long-running workflows
- **Subagents**: Diagram extractor, image generator, writer, compiler, publisher
- **Goal**: Generate complete documentation from codebase
- **Time**: 2-3 hours (multiple sessions)
- **Deliverable**: Publication-ready documentation (PDF/Word/HTML)

**19. Security Audit Agent** (Session 43-48)
- **Concepts**: Production deployment, security scanning, reporting
- **Goal**: Comprehensive security audit with remediation suggestions
- **Time**: 90 minutes
- **Deliverable**: Security audit report with fix recommendations

**20. Content Creation Pipeline** (Session 49-54)
- **Concepts**: Sequential subagents, state management, multi-format output
- **Subagents**: Researcher, writer, editor, visualizer, publisher
- **Goal**: Research topic → draft → edit → create visuals → publish
- **Time**: 2-3 hours (multiple sessions)
- **Deliverable**: Publication-ready blog post with images

**21. Automated Refactoring System** (Session 49-54)
- **Concepts**: Large-scale changes, testing, incremental commits
- **Goal**: Refactor entire codebase maintaining test coverage
- **Time**: 2-3 hours (multiple sessions)
- **Deliverable**: Refactored codebase with git history

**22. Smart Development Assistant** (Session 55-60)
- **Concepts**: Long-running sessions, feature tracking, verification
- **Goal**: Manage entire feature implementation from planning to deployment
- **Time**: 3-4 hours (multiple sessions)
- **Deliverable**: Fully implemented, tested, and documented feature

**23. Custom MCP Server** (Session 55-60)
- **Concepts**: SDK MCP servers, custom tools, resource management
- **Goal**: Build reusable MCP server for specific domain (e.g., analytics platform)
- **Time**: 2-3 hours (multiple sessions)
- **Deliverable**: Published, documented MCP server

**24. Multi-Tenant Agent Platform** (Session 61+)
- **Concepts**: Production deployment, isolation, credential management, monitoring
- **Goal**: Deploy secure, scalable agent platform serving multiple users
- **Time**: 4+ hours (multiple sessions)
- **Deliverable**: Production-ready agent platform with monitoring

---

## Common Pitfalls

### 1. Configuration Issues

**CLAUDE.md Being Ignored**
- **Problem**: Project-level CLAUDE.md file is not being loaded into context
- **Cause**: `settingSources` not set to `["project"]` in options
- **Solution**: Always set `settingSources: ["project"]` when using project configurations
- **Prevention**: Review initialization logs to confirm settings source

**Lost Context Between Runs**
- **Problem**: Agent starts fresh every time, losing previous conversation context
- **Cause**: Not capturing or reusing session IDs
- **Solution**: Capture `session_id` from init message and use `resume` option
- **Example**: Store session ID in database or file system for later resumption

### 2. Permission and Security Issues

**Permission Sprawl (Critical)**
- **Problem**: Agents have excessive tool permissions creating security risks
- **Cause**: Granting all tools without considering necessity
- **Solution**: Start with deny-all, allowlist only required tools per subagent
- **Best Practice**: Treat tool access like production IAM

**Files Edited Without Review**
- **Problem**: Agent modifying files without approval
- **Cause**: Using `acceptEdits` mode when you need review
- **Solution**: Use `default` mode and implement `canUseTool` callback
- **When to use acceptEdits**: Trusted workflows, isolated development environments

**Dangerous Commands Not Blocked**
- **Problem**: Agent can run destructive commands (`rm -rf`, `sudo`, `dd`)
- **Cause**: No hooks or permission rules blocking dangerous operations
- **Solution**: Implement PreToolUse hooks blocking dangerous patterns
- **Example**: Block commands containing `rm -rf`, `sudo`, `mkfs`, `dd`, `:(){:|:&};:`

**Credential Exposure**
- **Problem**: API keys or secrets visible in agent's environment
- **Cause**: Mounting directories containing `.env`, `.aws/credentials`, etc.
- **Solution**: Use proxy pattern for credential injection, mount only necessary directories read-only
- **Check before mounting**: `.env`, `.git-credentials`, `~/.aws`, `~/.config/gcloud`, service account keys

### 3. Architecture and Design Issues

**Attempting Too Much at Once**
- **Problem**: Agent tries to implement entire application in one session
- **Cause**: Overly ambitious prompts without incremental focus
- **Solution**: Break tasks into single-feature implementations
- **Best Practice**: One feature per session with explicit verification

**Context Window Exhaustion**
- **Problem**: Agent becomes less effective as conversation grows
- **Cause**: Loading entire files, verbose logging, no context management
- **Solution**: Use agentic search (grep/tail), implement compaction, use subagents for isolation
- **Optimization**: Load only relevant portions, summarize intermediate results

**Incomplete Testing**
- **Problem**: Agent marks features complete without verification
- **Cause**: No explicit testing requirements in prompts
- **Solution**: Always include "run tests and verify" in task description
- **Best Practice**: Use TDD workflow: write tests first, implement to pass

**Ungoverned Memory**
- **Problem**: Agents drift or lose track of goals over long sessions
- **Cause**: No state management or progress tracking
- **Solution**: Use feature-list frameworks, progress tracking files (e.g., `claude-progress.txt`)
- **Pattern**: Orchestrator maintains global state, subagents have isolated context

### 4. Tool Usage Issues

**Over-Reliance on WebSearch**
- **Problem**: Agent making excessive web searches when local analysis would suffice
- **Cause**: Unclear prompts about information sources
- **Solution**: Be explicit about using local files vs. web research
- **Example**: "Analyze the existing codebase" vs. "Research best practices online"

**Inefficient File Operations**
- **Problem**: Reading entire large files when only small portions needed
- **Cause**: Not using grep/tail for targeted extraction
- **Solution**: Guide agent to use search tools before full reads
- **Pattern**: Grep for pattern → Read specific lines → Edit precisely

**Bash Command Failures**
- **Problem**: Commands fail due to environment assumptions
- **Cause**: Different shell, missing dependencies, path issues
- **Solution**: Verify environment, handle errors gracefully, use explicit paths
- **Best Practice**: Test bash commands in target environment first

### 5. Integration and MCP Issues

**MCP Server Connection Failures**
- **Problem**: MCP servers fail to connect or timeout
- **Cause**: Incorrect configuration, missing dependencies, environment variables
- **Solution**: Use `--mcp-debug` flag, verify server installation, check logs
- **Common causes**: Wrong command path, missing npm packages, incorrect environment variables

**OAuth/Authentication Issues**
- **Problem**: MCP servers requiring OAuth fail to authenticate
- **Cause**: OAuth2 authentication not currently supported in SDK
- **Solution**: Use API key-based MCP servers or implement proxy with auth
- **Workaround**: Use environment variables for credentials where supported

### 6. Deployment and Production Issues

**Resource Exhaustion in Containers**
- **Problem**: Containers running out of memory or disk space
- **Cause**: Insufficient resource allocation
- **Solution**: Allocate minimum 1GiB RAM, 5GiB disk per instance
- **Monitoring**: Track resource usage and adjust limits

**Network Isolation Breaking Functionality**
- **Problem**: Agent can't reach required services in sandboxed environment
- **Cause**: Too restrictive network policies
- **Solution**: Use Unix socket proxy pattern for controlled external access
- **Pattern**: `--network none` with mounted proxy socket

**Agent Loops and Runaway Execution**
- **Problem**: Agent gets stuck in infinite loops consuming tokens
- **Cause**: No turn limits or termination conditions
- **Solution**: Set `maxTurns` property, implement timeout mechanisms
- **Monitoring**: Track execution time and token usage per session

### 7. Streaming and Message Handling Issues

**Message Filtering Too Aggressive**
- **Problem**: Missing important information by filtering out system messages
- **Cause**: Only displaying text blocks, ignoring metadata
- **Solution**: Review all message types during development, filter for production
- **Debug**: Temporarily log all raw messages to understand flow

**Not Handling Error Messages**
- **Problem**: Silent failures when tools fail
- **Cause**: Not checking for `error_during_execution` result type
- **Solution**: Always handle error result types explicitly
- **Pattern**: Check `message.subtype === "error_during_execution"`

### 8. Team and Collaboration Issues

**Inconsistent Configurations Across Team**
- **Problem**: Agents behave differently for different developers
- **Cause**: Using user-level configs instead of project-level
- **Solution**: Check `.claude/settings.json` and `.mcp.json` into version control
- **Best Practice**: Document required configurations in project README

**Slash Commands and Skills Not Shared**
- **Problem**: Custom commands only work on one machine
- **Cause**: Commands defined in user directory (`~/.claude/`)
- **Solution**: Define in project directory (`.claude/commands/`, `.claude/skills/`)
- **Version Control**: Commit `.claude/` directory for team sharing

---

## Time Investment Analysis

### Minimum Viable Competency
**Duration**: 6-8 hours (12-16 sessions of 30 minutes each)

**What you'll achieve:**
- Build basic agents using core tools (Read, Edit, Glob, Grep, Bash)
- Understand the agent loop and message streaming
- Implement basic permissions and safety measures
- Complete 3-5 beginner projects successfully
- Debug common configuration issues

**Skill level:**
- Can build simple automation agents for personal use
- Understand when to use agents vs. direct API calls
- Handle basic error scenarios
- Implement file operations safely

**Typical projects at this level:**
- TODO aggregators
- Simple code formatters
- Git commit message generators
- Basic test runners

### Comfortable Proficiency
**Duration**: 15-20 hours (30-40 sessions of 30 minutes each)

**What you'll achieve:**
- Master permission system (hooks, callbacks, modes)
- Build multi-turn conversational agents with session management
- Implement MCP integrations for external systems
- Create basic multi-agent systems with subagents
- Deploy agents with proper security measures
- Complete 8-12 intermediate projects

**Skill level:**
- Build production-ready agents for team use
- Design agent architectures for complex workflows
- Implement comprehensive testing and validation
- Handle edge cases and error recovery
- Optimize for token usage and performance

**Typical projects at this level:**
- Pull request review systems
- API documentation generators
- Database migration tools
- Email triage assistants
- CI/CD integration agents

### Advanced Mastery
**Duration**: 40+ hours (80+ sessions of 30 minutes each)

**What you'll achieve:**
- Design complex multi-agent orchestration systems
- Build production-grade long-running agents
- Implement advanced security and isolation patterns
- Create custom MCP servers and tools
- Optimize for performance and cost at scale
- Deploy to production with monitoring and observability
- Contribute to open-source agent frameworks

**Skill level:**
- Architect enterprise-grade agent systems
- Optimize token usage and reduce costs by 30-50%
- Implement sophisticated context management strategies
- Design fault-tolerant, recoverable workflows
- Build reusable agent frameworks and libraries
- Mentor others on agent development

**Typical projects at this level:**
- Documentation pipeline systems (7+ agent orchestration)
- Content creation workflows (research → draft → edit → publish)
- Security audit platforms
- Multi-tenant agent hosting platforms
- Custom domain-specific MCP servers
- Large-scale refactoring systems

### Continuous Learning Beyond Mastery

**Areas for ongoing development:**
- Emerging MCP server ecosystem
- New SDK features and capabilities
- Advanced optimization techniques
- Community best practices
- Domain-specific agent patterns
- Novel architectural approaches

**Time commitment**: 2-4 hours per week staying current with:
- SDK changelog and updates
- New MCP servers and integrations
- Community examples and patterns
- Research papers on agent architectures
- Case studies from production deployments

---

## Tools & Setup Requirements

### Development Environment

**Required Software:**

1. **Claude Code CLI**
   ```bash
   # macOS/Linux/WSL
   curl -fsSL https://claude.ai/install.sh | bash

   # Or via Homebrew
   brew install --cask claude-code

   # Or via npm
   npm install -g @anthropic-ai/claude-code
   ```

2. **Language Runtime**
   - **Python**: Version 3.10 or higher
   - **TypeScript/JavaScript**: Node.js 18 or higher

3. **SDK Package**
   ```bash
   # TypeScript
   npm install @anthropic-ai/claude-agent-sdk

   # Python (with uv - recommended)
   uv init && uv add claude-agent-sdk

   # Python (with pip)
   python3 -m venv .venv && source .venv/bin/activate
   pip3 install claude-agent-sdk
   ```

**Recommended Tools:**

1. **Package Managers**
   - **uv** (Python): `curl -LsSf https://astral.sh/uv/install.sh | sh`
   - **Bun** (TypeScript alternative): `curl -fsSL https://bun.sh/install | bash`

2. **Version Control**
   - **Git**: For managing code and agent configurations
   - **GitHub CLI** (`gh`): For GitHub integrations and PR management

3. **Code Editor**
   - **VS Code** with extensions:
     - Python or TypeScript language support
     - JSON/YAML validation
     - Markdown preview
   - **JetBrains IDEs**: With Claude Agent plugin support

4. **Container Runtime** (for production deployment)
   - **Docker Desktop**: For local container development
   - **Docker CLI**: For production deployments

### Configuration Files

**Essential Project Files:**

1. **.env** - API credentials
   ```bash
   ANTHROPIC_API_KEY=your-api-key-here
   ```

2. **.claude/settings.json** - Project-level agent configuration
   ```json
   {
     "allowedTools": ["Read", "Edit", "Glob", "Grep", "Bash"],
     "permissionMode": "default",
     "permissions": {
       "allow": ["npm test", "git status"],
       "deny": ["rm -rf", "sudo"],
       "ask": ["git push", "npm publish"]
     }
   }
   ```

3. **.mcp.json** - MCP server configurations
   ```json
   {
     "mcpServers": {
       "filesystem": {
         "command": "npx",
         "args": ["@modelcontextprotocol/server-filesystem"],
         "env": {
           "ALLOWED_PATHS": "/path/to/project"
         }
       }
     }
   }
   ```

4. **CLAUDE.md** or **.claude/CLAUDE.md** - Project context
   ```markdown
   # Project: My Agent System

   ## Code Style
   - Use TypeScript strict mode
   - Follow Airbnb style guide
   - Always write tests for new features

   ## Common Commands
   - Test: `npm test`
   - Build: `npm run build`
   - Lint: `npm run lint`
   ```

**Optional Project Files:**

5. **.claude/commands/*.md** - Custom slash commands
6. **.claude/skills/*.md** - Reusable agent skills
7. **.claude/agents/*.md** - Subagent definitions

### System Requirements

**Development Machine:**
- **RAM**: 4GB minimum, 8GB recommended
- **Disk**: 10GB free space (for dependencies and agent workspaces)
- **CPU**: Modern multi-core processor (agent operations can be CPU-intensive)
- **OS**: macOS, Linux, Windows (WSL recommended)

**Production Hosting (per agent instance):**
- **RAM**: 1GB minimum, 2GB recommended
- **Disk**: 5GB for working directory and dependencies
- **CPU**: 1 vCPU minimum
- **Network**: Outbound HTTPS to `api.anthropic.com` (or configured API provider)

### API and Service Accounts

**Required:**
1. **Anthropic API Account**
   - Sign up: https://console.anthropic.com/
   - Generate API key
   - Verify rate limits and quotas

**Optional (for advanced features):**

2. **MCP Service Integrations**
   - GitHub account + Personal Access Token (for GitHub MCP)
   - Database credentials (for database MCP servers)
   - Cloud provider accounts (AWS, GCP, Azure for respective MCPs)

3. **Sandbox Providers** (for production deployment)
   - Cloudflare account (Cloudflare Sandboxes)
   - Modal account (Modal Sandboxes)
   - E2B account (E2B environments)
   - Fly.io account (Fly Machines)

4. **Alternative API Providers**
   - AWS account (for Bedrock)
   - Google Cloud account (for Vertex AI)
   - Azure account (for Azure AI Foundry)

### Network Requirements

**Development:**
- Outbound HTTPS (443) to `api.anthropic.com`
- Outbound access for MCP server connections (various ports)
- Outbound access for npm/pip package downloads

**Production:**
- Controlled outbound HTTPS via proxy (recommended)
- Unix socket communication for isolated environments
- Access to MCP server endpoints (database ports, API endpoints)

### Validation Checklist

Before starting your learning journey, verify:

- [ ] Claude Code CLI installed and authenticated (`claude --version`)
- [ ] Language runtime installed (Python 3.10+ or Node.js 18+)
- [ ] SDK package installed (verify with test import)
- [ ] API key set in environment or `.env` file
- [ ] Git installed and configured
- [ ] Code editor set up with syntax highlighting
- [ ] First "Hello World" agent runs successfully
- [ ] Can capture and view streaming messages
- [ ] Basic file operations work (Read, Edit)
- [ ] Project directory structure created

**Quick Validation Script:**

```typescript
// test-setup.ts
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "What files are in this directory?",
  options: { allowedTools: ["Bash", "Glob"] }
})) {
  console.log(message);
}
```

Run this to confirm everything is working before starting the curriculum.

---

## Sources

This research compilation draws from the following sources:

**Official Documentation:**
- [Claude Agent SDK Overview](https://platform.claude.com/docs/en/agent-sdk/overview)
- [Claude Agent SDK Quickstart](https://platform.claude.com/docs/en/agent-sdk/quickstart)
- [Claude Agent SDK Subagents](https://platform.claude.com/docs/en/agent-sdk/subagents)
- [Claude Agent SDK MCP Integration](https://platform.claude.com/docs/en/agent-sdk/mcp)
- [Claude Agent SDK Sessions](https://platform.claude.com/docs/en/agent-sdk/sessions)
- [Claude Agent SDK Permissions](https://platform.claude.com/docs/en/agent-sdk/permissions)
- [Claude Agent SDK Secure Deployment](https://platform.claude.com/docs/en/agent-sdk/secure-deployment)
- [Claude Agent SDK Hosting](https://platform.claude.com/docs/en/agent-sdk/hosting)

**Official Engineering Blog:**
- [Building Agents with the Claude Agent SDK](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk)
- [Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Claude Code Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices)

**Community Tutorials:**
- [Claude Agent SDK Tutorial - DataCamp](https://www.datacamp.com/tutorial/how-to-use-claude-agent-sdk)
- [Getting Started with Claude Agent SDK - KDnuggets](https://www.kdnuggets.com/getting-started-with-the-claude-agent-sdk)
- [Claude Agent SDK Best Practices - Skywork AI](https://skywork.ai/blog/claude-agent-sdk-best-practices-ai-agents-2025/)
- [How to Use Claude Agent SDK - Skywork AI](https://skywork.ai/blog/how-to-use-claude-agent-sdk-step-by-step-ai-agent-tutorial/)
- [Claude Agent Skills Deep Dive](https://leehanchung.github.io/blogs/2025/10/26/claude-skills-deep-dive/)

**Example Repositories:**
- [Claude Agent SDK Demos - Official](https://github.com/anthropics/claude-agent-sdk-demos)
- [Multi-Agent Observability System](https://github.com/disler/claude-code-hooks-multi-agent-observability)
- [Intelligent Automation Repository](https://github.com/wshobson/agents)

**MCP Resources:**
- [Model Context Protocol - Official GitHub](https://github.com/modelcontextprotocol/servers)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [MCP Registry](https://modelcontextprotocol.io/examples)
- [Top MCP Servers 2025 - CyberPress](https://cyberpress.org/best-mcp-servers/)
- [Top MCP Servers 2025 - GBHackers](https://gbhackers.com/best-mcp-model-context-protocol-servers/)

**Community Support:**
- [Claude Help Center](https://support.claude.com/en/)
- [Anthropic API Support](https://support.anthropic.com/en/articles/8114535-where-can-i-go-for-api-support-and-assistance)
- [ClaudeLog - Community Resources](https://claudelog.com/)

---

*Document compiled: December 16, 2025*
*Research conducted using web search, official documentation analysis, and community resource evaluation*
