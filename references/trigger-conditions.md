# Trigger Conditions Reference

This document provides detailed signal patterns for each category of human assistance triggers. Use these patterns to recognize when you should proactively request help.

## Category 1: Code Understanding Obstacles

### Strong Signals (Ask Immediately)

- You encounter code that manipulates data in ways that seem contradictory or nonsensical without domain context
- You find business logic with conditional branches that depend on domain concepts not explained anywhere in the codebase
- You see code that appears to intentionally deviate from standard practices (e.g., swallowing exceptions, ignoring return values, using magic numbers) and you cannot determine if this is intentional or a bug
- You encounter naming that suggests one behavior but the implementation does something different, and there is no documentation to explain the discrepancy
- You need to modify code that has complex state management, and you cannot trace the full lifecycle of the state
- You encounter integration points with external systems (internal APIs, message queues, shared databases) where the contract is unclear

### Moderate Signals (Investigate First, Then Ask)

- Code has comments in a language you cannot translate, and the comments appear to explain critical logic
- You see patterns that look like workarounds or hacks, but you are not sure what problem they solve
- A function or module has been modified many times by different authors, and the current intent is unclear
- You find TODO/FIXME/HACK comments that suggest known issues but do not explain the full context

### Weak Signals (Likely Resolvable Without Help)

- Code style is inconsistent — this is usually not worth asking about
- Variable names are not ideal — you can usually infer meaning from usage
- Code is more complex than necessary — you can understand it, just not why it was written that way

## Category 2: Requirement Ambiguity

### Strong Signals (Ask Immediately)

- Two requirements in the same document contradict each other
- A requirement uses language like "should," "may," or "could" in a way that leaves the implementation open
- Edge cases are not specified for a feature that clearly has edge cases (e.g., "display user list" — but what about empty lists? pagination? deleted users?)
- The scope of a task is unclear — "improve performance" without specifying what metric or threshold
- A requirement references a concept or entity that is not defined anywhere accessible

### Moderate Signals (Investigate First, Then Ask)

- The requirement is clear about the happy path but silent about error handling
- Priority between conflicting features is not specified
- The requirement mentions "like [existing feature]" but you are not sure which aspects should be replicated
- Acceptance criteria are vague or missing

### Weak Signals (Likely Resolvable Without Help)

- Minor UI details not specified — you can follow existing patterns
- Ordering or formatting preferences not stated — you can use reasonable defaults
- The requirement is clear but the implementation is complex — this is a coding challenge, not an ambiguity

## Category 3: Technology Selection Confusion

### Strong Signals (Ask Immediately)

- You need to choose between approaches that have different data models, and the choice affects future features
- The choice involves a new dependency that would be hard to remove later
- Existing code uses one pattern but a new feature might benefit from a different one, and mixing them could cause confusion
- Performance characteristics differ significantly between options, and the requirements do not specify performance needs
- You need to decide between extending an existing abstraction vs. creating a new one

### Moderate Signals (Investigate First, Then Ask)

- Multiple libraries solve the same problem, and you are not sure which the team prefers
- The codebase has inconsistent patterns for similar problems, and you need to decide which to follow
- You need to choose between a quick solution and a more robust one, and the trade-off is not clear from requirements

### Weak Signals (Likely Resolvable Without Help)

- Two approaches are functionally equivalent and the choice is purely aesthetic
- One approach is clearly better based on existing codebase patterns
- The decision is easily reversible (can be refactored later with minimal cost)

## Category 4: Problem-Solving Bottleneck

### Strong Signals (Ask Immediately)

- You have tried 3+ distinct approaches and none have worked
- The error message suggests a problem outside your code (environment, infrastructure, permissions) that you cannot diagnose
- You suspect a race condition, concurrency issue, or timing-dependent bug that is hard to reproduce
- The problem involves integration with a system you cannot directly inspect or test
- You are spending more than 15 minutes on a problem that should take 5 minutes

### Moderate Signals (Investigate First, Then Ask)

- You have tried 2 approaches and both partially worked but have different issues
- The problem is intermittent and you cannot reliably reproduce it
- You have a theory about the root cause but cannot confirm it with the tools available

### Weak Signals (Likely Resolvable Without Help)

- You have tried one approach and it did not work — try a different approach before asking
- The problem is well-documented online with known solutions
- You are making steady progress but the problem is just taking time

## Decision Framework

When you encounter a situation and are unsure whether to request help, use this quick decision tree:

```
Is this a strong signal?
  → Yes: Request help immediately
  → No: Is this a moderate signal?
    → Yes: Spend 5-10 minutes investigating, then request help if still unresolved
    → No: This is a weak signal. Resolve it yourself. Only ask if it becomes moderate or strong.
```

Remember: the cost of asking unnecessarily is a small interruption. The cost of not asking when you should is potentially hours of wasted work or an incorrect implementation. When in doubt, lean toward asking — but do your homework first.
