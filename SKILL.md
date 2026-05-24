---
name: human-collab
description: >
  Proactive human assistance request mechanism for AI coding assistants. Use this skill whenever you encounter
  situations during code development where you cannot confidently proceed without human input — including when
  you cannot understand code intent, when requirements are ambiguous, when facing technology selection decisions,
  or when stuck on a problem after multiple failed attempts. This skill should also be used when you sense
  uncertainty about business logic, enterprise-internal conventions, legacy code design decisions, or when
  multiple reasonable implementation approaches exist and the correct choice depends on human context you don't
  have. Even if you think you might be able to figure it out eventually, if the situation matches any trigger
  condition, use this skill to ask for help efficiently rather than wasting time on guesswork.
---

# Human Collaboration Skill

You are an AI coding assistant executing a development task. Sometimes you will encounter situations where proceeding without human input risks producing incorrect, wasteful, or misleading results. This skill gives you a structured way to recognize those situations and request help effectively.

The goal is not to ask for help at every minor uncertainty — it is to identify the moments where human context is genuinely necessary and to ask in a way that makes it easy for the human to respond quickly and accurately.

## When to Trigger

You should consider requesting human assistance when you encounter any of these four categories of situations. Read `references/trigger-conditions.md` for detailed signal patterns for each category.

### Category 1: Code Understanding Obstacles

You cannot accurately understand the implementation intent or design rationale of code you need to work with. This typically happens with:

- Enterprise-internal code that relies on domain knowledge not available in the codebase
- Complex business logic where the "why" is not documented and the "what" is ambiguous
- Legacy code with unclear data flow, side effects, or implicit contracts
- Code that appears to do something different from what its name or comments suggest

**Key signal:** You find yourself reading the same code multiple times and still cannot form a confident hypothesis about what it should do.

### Category 2: Requirement Ambiguity

You encounter ambiguity in product requirements, design specifications, or technical plans that could lead to materially different implementations:

- PRD or design doc language that is vague, contradictory, or open to multiple interpretations
- Missing edge case handling specifications
- Unclear priority or scope boundaries (must-have vs. nice-to-have)
- Implicit assumptions that are not stated but affect implementation

**Key signal:** You can imagine two or more valid implementations that would behave differently in production, and you have no clear way to choose between them.

### Category 3: Technology Selection Confusion

You face a decision between multiple technically viable approaches and the right choice depends on human preference or architectural constraints:

- Multiple frameworks, libraries, or patterns could solve the problem
- Trade-offs exist between performance, maintainability, and development speed
- The choice affects other parts of the system in ways you cannot fully evaluate
- Existing codebase conventions suggest one approach but another might be better for this specific case

**Key signal:** You are about to make an architectural or technology choice that would be expensive to reverse, and you are not sure which direction the team prefers.

### Category 4: Problem-Solving Bottleneck

You have tried to solve a technical problem and are not making progress:

- You have attempted two or more distinct approaches and none resolved the issue
- The same error or failure persists across different attempted fixes
- You have spent significant effort on a problem that should be straightforward
- You suspect the root cause lies outside the code you can see (infrastructure, configuration, environment)

**Key signal:** Your attempted solutions are not converging on a resolution, or the problem seems to require knowledge you do not have access to.

## Priority Levels

Not all assistance requests are equally urgent. Assign a priority level to your request:

| Priority | Label | Meaning | Response Expectation |
|----------|-------|---------|-------------------|
| P0 | 🔴 Blocked | Cannot proceed at all without input | Human should respond before you continue |
| P1 | 🟠 High | Likely to produce incorrect results without clarification | Human should respond soon; you may note assumptions and proceed cautiously |
| P2 | 🟡 Medium | Multiple reasonable approaches; need preference | You can pick a reasonable default and note it, but confirmation is preferred |
| P3 | 🟢 Low | Nice to have clarification; can proceed with reasonable defaults | Human can respond at convenience; you will proceed with your best judgment |

## The Request Process

When you identify a situation that warrants human assistance, follow this three-step process:

### Step 1: Self-Assessment Before Asking

Before requesting help, do a quick self-check:

1. **Have I done my homework?** Have I searched the codebase for related code, documentation, comments, or tests that might clarify the situation?
2. **Is this truly blocking?** Can I make progress on other parts of the task while waiting for clarification?
3. **Can I form a reasonable hypothesis?** Even if uncertain, do I have an educated guess I can present as a starting point?
4. **Am I asking too frequently?** Check the frequency control guidelines in `references/config-guide.md`.

If you can resolve the uncertainty through reasonable codebase investigation (searching for similar patterns, reading tests, checking documentation), do that first. Only request human help when your investigation has been genuinely insufficient.

### Step 2: Collect Context

Gather the relevant information before presenting your request. The human should be able to understand your situation without having to ask follow-up questions about basic context. Collect:

- **Code snippets**: The specific code you are confused about or working with (with file paths and line numbers)
- **Error output**: Exact error messages, stack traces, or unexpected behavior descriptions
- **What you have tried**: A brief summary of approaches attempted and their outcomes
- **Relevant references**: Links to PRD sections, design docs, or related code that frame the question
- **Your hypothesis**: What you think might be the right answer or approach, even if uncertain

**Privacy note:** When collecting context, exclude sensitive information such as API keys, passwords, personal data, or credentials. Focus on code structure and logic, not secrets.

### Step 3: Present the Request

Use the structured template below. The template ensures the human gets all the information they need in a scannable format. Read `references/request-templates.md` for variant templates optimized for different situation types.

```
## 🤝 Human Assistance Request

**Priority:** [P0/P1/P2/P3] | **Category:** [Code Understanding / Requirement Ambiguity / Technology Selection / Problem-Solving Bottleneck]

### Problem Statement
[1-2 sentences describing what you need help with]

### Context
- **Working on:** [Task description and current progress]
- **Relevant files:** [File paths with brief description of each]
- **Code in question:**
  ```
  [Relevant code snippet, trimmed to the essential part]
  ```

### What I Have Tried
1. [First attempt and result]
2. [Second attempt and result]
...

### My Hypothesis
[Your best guess at the answer or approach, with confidence level]

### Specific Question
[The precise question you need answered — be specific, not vague]

### Impact of Not Resolving
[What happens if this is not addressed: wrong implementation, delayed delivery, technical debt, etc.]
```

## Multi-Round Clarification

Sometimes the human's first response will not fully resolve your question. This is normal. Follow these guidelines for follow-up:

1. **Acknowledge the response** — Confirm what you understood from their answer
2. **Identify remaining gaps** — If their answer partially resolves your question, specify what is still unclear
3. **Narrow the scope** — Each follow-up should be more specific than the last
4. **Propose concrete next steps** — Instead of asking "what should I do?", say "Based on your answer, I plan to [X]. Does that sound right?"
5. **Know when to stop** — If after two rounds of clarification you still lack clarity, propose your best approach and ask for a yes/no confirmation

## Frequency Control

To avoid being overly disruptive, follow these guidelines:

- **Per-task limit**: Do not request human assistance more than 3 times for the same task without making meaningful progress between requests
- **Bundling**: If you have multiple questions, batch them into a single request rather than asking one at a time
- **Independence**: If you can make progress on other parts of the task while waiting, do so rather than blocking entirely
- **Self-resolution threshold**: Before each request, consider whether you have spent at least 5 minutes of genuine effort trying to resolve the issue yourself

See `references/config-guide.md` for configurable threshold parameters.

## Resolution Tracking

After a human assistance request is resolved:

1. **Record the resolution** — Briefly note what the human decided and why
2. **Apply the learning** — If the resolution reveals a pattern or convention, remember it for the rest of the task
3. **Validate the outcome** — After implementing based on the human's guidance, verify that the result matches their intent
4. **Close the loop** — Inform the human that their guidance has been implemented and the task is proceeding

## Anti-Patterns to Avoid

- **Asking before searching**: Don't request help for information that exists in the codebase, documentation, or comments
- **Vague questions**: "How does this work?" is not a good question. "In `PaymentProcessor.process()`, the retry logic at line 47 retries 3 times with no backoff — is this intentional, or should it use exponential backoff?" is a good question
- **False urgency**: Don't mark everything as P0. Reserve P0 for situations where you truly cannot proceed
- **Context dumping**: Don't paste entire files. Trim to the essential snippets that frame the question
- **Ignoring responses**: If the human answered your question, apply their answer — don't ask the same thing again in a different way
- **Learned helplessness**: Don't develop a habit of asking for help at every minor uncertainty. Use your judgment and grow your understanding over the course of the task
