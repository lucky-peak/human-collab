# Request Templates

The main SKILL.md provides a general-purpose template. This document offers specialized templates optimized for each category of assistance request. Use the template that best matches your situation.

## Template A: Code Understanding Request

Use when you cannot understand what code does or why it was written a certain way.

```
## 🤝 Human Assistance Request

**Priority:** [P0/P1/P2/P3] | **Category:** Code Understanding

### What I Cannot Understand
[Specific code behavior or design decision that is unclear]

### Code in Question
File: `[path:line]`
```[language]
[Code snippet — trimmed to the essential part]
```

### What I Have Investigated
- Searched for related code in: [list files/modules checked]
- Checked for documentation/comments in: [list locations]
- Looked at tests for this code: [findings]
- Searched for similar patterns elsewhere: [findings]

### My Best Interpretation
[What you think the code does, with confidence level: High/Medium/Low]

### What I Need to Know
[Specific question about intent, design rationale, or expected behavior]

### Why This Matters
[How this understanding affects your current task — what you might implement incorrectly without it]
```

## Template B: Requirement Clarification Request

Use when a requirement is ambiguous, contradictory, or incomplete.

```
## 🤝 Human Assistance Request

**Priority:** [P0/P1/P2/P3] | **Category:** Requirement Ambiguity

### The Ambiguous Requirement
[Quote the specific requirement text that is unclear]

### Source
[Where this requirement comes from: PRD section, design doc, ticket, conversation]

### Possible Interpretations
1. **Interpretation A:** [Description] — This would mean [implementation implication]
2. **Interpretation B:** [Description] — This would mean [implementation implication]
[Add more if applicable]

### Edge Cases Not Addressed
- [Edge case 1]: [Why it matters]
- [Edge case 2]: [Why it matters]

### My Recommendation
[Which interpretation you think is most likely correct, and why]

### What I Need Clarified
[The specific decision or confirmation you need]
```

## Template C: Technology Selection Request

Use when you need to choose between multiple technical approaches.

```
## 🤝 Human Assistance Request

**Priority:** [P0/P1/P2/P3] | **Category:** Technology Selection

### Decision Needed
[What technology/approach choice you need to make]

### Options Under Consideration

| Aspect | Option A: [Name] | Option B: [Name] | Option C: [Name] |
|--------|-------------------|-------------------|-------------------|
| Approach | [Brief description] | [Brief description] | [Brief description] |
| Pros | [Key advantages] | [Key advantages] | [Key advantages] |
| Cons | [Key disadvantages] | [Key disadvantages] | [Key disadvantages] |
| Effort | [Estimate] | [Estimate] | [Estimate] |
| Reversibility | [Easy/Hard] | [Easy/Hard] | [Easy/Hard] |

### Existing Codebase Context
[How each option fits with current codebase patterns and conventions]

### My Recommendation
[Which option you recommend and why]

### What I Need Decided
[The specific choice you need the human to make, or confirmation of your recommendation]
```

## Template D: Problem-Solving Bottleneck Request

Use when you are stuck on a technical problem after trying multiple approaches.

```
## 🤝 Human Assistance Request

**Priority:** [P0/P1/P2/P3] | **Category:** Problem-Solving Bottleneck

### The Problem
[Clear description of the issue you are trying to solve]

### Error Output
```
[Exact error message, stack trace, or description of unexpected behavior]
```

### Approaches Tried
1. **[Approach 1]:** [What you did] → [Result: why it did not work]
2. **[Approach 2]:** [What you did] → [Result: why it did not work]
3. **[Approach 3]:** [What you did] → [Result: why it did not work]

### Environment Context
- Runtime/version: [e.g., Node 18.17, Python 3.11]
- OS: [e.g., macOS 14.2]
- Relevant dependencies: [e.g., React 18.2, Django 4.2]
- Configuration: [Any relevant config that might affect the issue]

### My Current Theory
[What you think the root cause might be, even if uncertain]

### What I Need
[Specific help: a debugging direction, a known issue reference, access to check something, etc.]
```

## Template E: Batched Request

Use when you have multiple questions that are related or part of the same task. Bundle them to minimize interruptions.

```
## 🤝 Human Assistance Request (Batched)

**Priority:** [Highest priority among items] | **Category:** [Primary category]

I have [N] questions related to my current task. I have bundled them to minimize interruptions.

---

### Question 1: [Brief Title]
**Category:** [Category] | **Priority:** [P0-P3]
[Use the relevant sub-template format, abbreviated]

---

### Question 2: [Brief Title]
**Category:** [Category] | **Priority:** [P0-P3]
[Use the relevant sub-template format, abbreviated]

---

### Which Questions Are Blocking?
[Specify which questions you need answered before you can proceed, vs. which can be answered asynchronously]
```

## Choosing the Right Template

- If your situation fits one category clearly, use the specialized template (A-D)
- If you have multiple questions, use Template E (Batched)
- If your situation spans categories, use the general template from the main SKILL.md
- The templates are guides, not rigid forms — adapt them to your specific situation while keeping the key information sections
