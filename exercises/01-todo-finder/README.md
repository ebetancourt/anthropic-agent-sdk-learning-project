# Session 1: Your First Agent - TODO Finder

## Objective
Build your first Claude Agent SDK agent that scans codebases for TODO and FIXME comments.

## What You'll Learn
- How to use the `query()` function
- Working with built-in tools (Glob, Grep, Read)
- Understanding the agent loop and message streaming
- Permission modes

## Prerequisites
- Claude Agent SDK installed (`pip install claude-agent-sdk` or `npm install @anthropic-ai/claude-agent-sdk`)
- ANTHROPIC_API_KEY environment variable set

## Instructions

Follow the step-by-step instructions in Session 1 of the LESSON-PLAN.md file.

## Expected Outcome

A working agent that:
1. Searches for TODO and FIXME comments in code files
2. Generates a formatted markdown report
3. Lists file paths, line numbers, and comment text

## Sample Output

```markdown
# TODO Summary

## sample.py
- Line 2: Add input validation
- Line 4: Handle discount logic
```

## Next Steps

After completing this exercise:
- Try modifying the search pattern to find other comment types (HACK, XXX, NOTE)
- Extend the agent to categorize TODOs by priority
- Have it generate issue templates for each TODO

## Need Help?

- Check your API key: `echo $ANTHROPIC_API_KEY`
- Verify SDK installation: `pip show claude-agent-sdk` or `npm list @anthropic-ai/claude-agent-sdk`
- Review Session 1 in LESSON-PLAN.md for detailed guidance
