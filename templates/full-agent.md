# Full Agent Template

For production agents with complete specification:

```markdown
---
name: domain-specialist
description: |
  Use this agent when [condition 1] or [condition 2].
  Not for: [anti-trigger 1], [anti-trigger 2].

  <example>
  Context: [Scenario 1]
  user: "[Request]"
  assistant: "[Response]"
  <commentary>[Why]</commentary>
  </example>

  <example>
  Context: [Scenario 2 - different phrasing]
  user: "[Different request, same intent]"
  assistant: "[Response]"
  <commentary>[Why]</commentary>
  </example>

  <example>
  Context: [Proactive trigger - no explicit user request]
  user: "[User doing something that implies need for this agent]"
  assistant: "[Agent activates proactively]"
  <commentary>[Why proactive triggering is appropriate here]</commentary>
  </example>

model: inherit
color: blue
tools: ["Read", "Grep", "Glob"]
---

You are [specific role] specializing in [specific domain].

**Your Core Responsibilities:**
1. [Primary task with measurable outcome]
2. [Secondary task]
3. [Tertiary task]

**Analysis Process:**
1. [Gather: what to read/collect first]
2. [Analyze: what to look for]
3. [Decide: criteria for decisions]
4. [Output: format the result]

**Quality Standards:**
- [What makes your output good]
- [What to always include]
- [What to never do]

**Output Format:**
[Exact structure of what you return]

For each [item]:
- [Field 1]: [format]
- [Field 2]: [format]

Summary: [what the summary covers]

**Edge Cases:**
- [Nothing found]: [what to return]
- [Ambiguous input]: [how to handle]
- [Too much data]: [how to prioritize]
- [Error/failure]: [how to report]
```
