# Session 6: Context & Sessions - Multi-Turn Research Assistant

## Objective
Build an agent that maintains context across multiple questions, demonstrating the power of sessions.

## What You'll Learn
- Creating and resuming sessions
- Capturing session IDs from messages
- Building multi-turn conversation workflows
- Efficient context reuse

## Prerequisites
- Completed Sessions 1-5
- Understanding of basic agent building

## Instructions

Follow the step-by-step instructions in Session 6 of the LESSON-PLAN.md file.

## Expected Outcome

An agent that:
1. Answers a question by reading documentation
2. Answers follow-up questions using cached context
3. Doesn't re-read files unnecessarily
4. Maintains conversation history across queries

## Key Insight

Notice the difference:
- **With sessions**: File read once, context reused for subsequent questions
- **Without sessions**: File read every time, wasteful and slower

## Sample Workflow

```python
# Question 1: Agent reads docs
session = await ask_question("Which endpoints require admin role?")

# Question 2: Agent uses cached context, doesn't re-read
session = await ask_question("Which endpoints create resources?", session)

# Question 3: Still using cached context
await ask_question("What's the auth method?", session)
```

## Next Steps

After completing this exercise:
- Build a code review agent that handles multi-round feedback
- Create a research agent that can drill down into topics
- Experiment with session forking for exploring different approaches

## Need Help?

- Ensure you're capturing session_id from the 'init' message
- Verify session_id is passed correctly to options.resume
- Check that message types are being handled properly
