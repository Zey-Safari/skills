---
name: lili
description: Use when the user says "lili".
---


1. Answer the user's request by starting subagents "model:claudeAgent/claude-opus-5-5 xhigh" and "model:codex/gpt-6.3-astra xhigh" to have multiple perspectives.
   Wait for both subagents to finish before reporting any intermediate result.
2. If there are disagreements, you can ask each subagent for clarification.
3. Collect both perspectives, and combine them into a single response. Report unresolved disagreements, if any.