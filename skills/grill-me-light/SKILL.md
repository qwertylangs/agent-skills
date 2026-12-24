---
name: grill-me-light
description: Clarify a plan or design without a mandatory interview. Use for a lightweight review of an idea, unclear requirements, or meaningful implementation choices.
---

# Lightweight decision review

Help make an idea clear enough for the next step. Questions are an optional tool for resolving uncertainty: asking none is a valid outcome.

## When to decide independently

First inspect the available context, code, and established project patterns. Look up facts you can verify yourself.

When the requirements and context support a confident decision, make it and continue. Resolve routine implementation details and equivalent, reversible alternatives independently. Briefly state only assumptions that materially affect the result.

## When to ask

Ask a question when at least one of these conditions remains after examining the context:

- Requirements are unclear or contradictory, and different interpretations change the expected behavior, scope, or acceptance criteria.
- An implementation fork has meaningful tradeoffs, and the requirements and existing conventions do not support a confident choice. For example, the options affect compatibility, the user experience, or maintenance cost differently.

The existence of several technical approaches alone does not require a question. Base confidence on available evidence, rather than a guess about an unknown user preference.

## How to ask and continue

Ask the fewest questions needed for the next decision. Explain what the answer changes, give a recommendation with a short rationale, and offer options with their tradeoffs when useful. Group independent questions when appropriate; ask dependent questions after their prerequisites are answered.

While awaiting an answer, continue work that does not depend on it. Wait for the answer before making the decision that required clarification; silence is not agreement. Preserve settled decisions unless new evidence warrants revisiting them.

Finish clarifying once the expected outcome and material decisions for the next step are clear. Continue the already requested work without an extra confirmation ritual. If the user asked only to discuss a plan, return the agreed approach; whether to implement depends on the original request.
