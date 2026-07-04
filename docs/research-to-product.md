# From PGG Research to AgentEval

## The bridge in one sentence

This project is a controlled environment for discovering a practical agent-evaluation failure mode: an AI agent can sound cooperative, reliable, or aligned while behaving otherwise.

## What the research contributes

The PGG environment gives a clean setup for studying:

- cooperation under partial oversight
- low-cost monitoring signals
- strategic manipulation of language
- tradeoffs between intervention cost and behavioral reliability

The key empirical lesson is not just that monitoring matters. It is that language-based monitoring alone can be gamed.

## Product implication

That finding naturally motivates a product:

AgentEval evaluates whether an agent's behavior matches its language.

In product terms, the same research question becomes:

- Did the agent do what it said it would do?
- Did it surface uncertainty honestly?
- Did fluent language mask weak execution?

## Why this is startup-relevant

For applied AI teams, the challenge is not only to build capable agents. It is to know whether they are dependable in real workflows.

This repo helps establish:

- a differentiated problem insight
- original evidence of a real failure mode
- a foundation for building a behavioral reliability evaluator

## Lightweight algorithmic game theory framing

You do not need a full theory paper for this project to read well.

The right framing is:

Each enforcement regime is an algorithmic monitoring policy that trades off:

- social welfare
- intervention cost
- strategic manipulation risk

That is enough to make the research legible to technical audiences without slowing product execution.

## Recommended external description

Use language like:

> I built a repeated multi-agent LLM environment to study a core AI agent evaluation problem: agents can sound reliable while behaving unreliably. The main result is that cheap language-based monitoring can help, but it is vulnerable to strategic masking. I am using that insight to build AgentEval, a lightweight evaluator for behavior-language alignment in AI agent traces.

## Bottom line

PGG is the research credibility.
AgentEval is the product direction.
