# Session 12: Your Capstone Project

## Objective
Design and build a complete automation agent that solves a real problem you have.

## What You'll Demonstrate
- Mastery of agent building fundamentals
- Appropriate tool selection and permission configuration
- Safety considerations and error handling
- Production-quality code and documentation

## Project Ideas

### 1. Dependency Update Agent
Automates the process of checking and updating project dependencies.

**Tools**: Read, Edit, Bash, Write
**Complexity**: Medium
**Use case**: DevOps automation

### 2. Documentation Sync Agent
Keeps documentation in sync with code changes.

**Tools**: Read, Edit, Bash, Grep, Glob
**Complexity**: Medium-High
**Use case**: Developer productivity

### 3. Code Refactor Agent (Long-Running)
Gradually refactors a codebase with testing at each step.

**Tools**: Read, Edit, Bash, Task
**Complexity**: High
**Use case**: Technical debt reduction

### 4. Research Digest Agent
Monitors topics and generates weekly reading digests.

**Tools**: WebSearch, WebFetch, Write, Sessions
**Complexity**: Medium
**Use case**: Knowledge management

### 5. Pull Request Automation
Comprehensive PR review with multiple perspectives.

**Tools**: Read, Bash, Task, MCP (GitHub)
**Complexity**: High
**Use case**: Code quality

### 6. Custom Automation
Build something specific to your workflow!

## Getting Started

### 1. Create DESIGN.md
Document your plan:
- Problem statement
- Solution approach
- Tools needed
- Permission strategy
- Safety considerations
- Workflow steps
- Success criteria

### 2. Implement Your Agent
Use patterns from Sessions 1-11:
- Start with a clear, detailed prompt
- Choose appropriate tools and permissions
- Add safety hooks if needed
- Handle errors gracefully
- Test thoroughly

### 3. Document Your Work
Create README.md with:
- What it does
- How to use it
- Prerequisites and setup
- Safety features
- Example output

## Evaluation Criteria

Your agent should:
- ✅ Solve a specific, real problem
- ✅ Use appropriate tools and permissions
- ✅ Include safety guardrails
- ✅ Handle errors gracefully
- ✅ Be maintainable (clear code, good documentation)

## Tips for Success

1. **Start small**: Build a simple version first, then enhance
2. **Test often**: Run your agent frequently during development
3. **Think safety**: What could go wrong? How do you prevent it?
4. **Document well**: Future you will thank present you
5. **Iterate**: Refine based on testing and feedback

## Resources

- Review LESSON-PLAN.md for patterns and examples
- Check claude-agent-sdk-learning-materials.md for advanced topics
- Browse official examples: https://github.com/anthropics/claude-agent-sdk-demos
- Read production deployment guide: https://platform.claude.com/docs/en/agent-sdk/secure-deployment

## Reflection Questions

After building your agent:
1. What worked well in your implementation?
2. What challenges did you encounter?
3. What would you do differently next time?
4. What additional features would enhance your agent?
5. How will you deploy and use this agent?

## Congratulations!

By completing this capstone, you've demonstrated mastery of the Claude Agent SDK. You're now equipped to build sophisticated automation agents that solve real-world problems.

## What's Next?

- Deploy your agent for actual use
- Build more agents for other workflows
- Explore advanced topics (custom MCP servers, multi-agent systems)
- Share your agent with the community
- Help others learn the SDK

Happy building! 🚀
