---
guest: Hamel Husain & Shreya Shankar
title: "Why AI evals are the hottest new skill for product builders"
youtube_url: https://www.youtube.com/watch?v=BsWxPI9UM4c
publish_date: 2025-09-25
duration: "1:46:33"
tags:
  - ai-evals
  - product-management
  - llm
  - machine-learning
  - data-analysis
---

# Why AI evals are the hottest new skill for product builders

## Summary

Hamel Husain and Shreya Shankar, instructors of the world's most popular AI evals course on Maven, provide an in-depth practical guide to building effective evaluations for AI products. They demonstrate a systematic process for improving AI applications through error analysis, open coding, axial coding, and LLM-as-judge techniques. The conversation addresses common misconceptions about evals, the ongoing debate in the AI community about their importance, and why looking at your data is the highest ROI activity for AI product builders.

## Key Ideas

### What Are Evals?
- [[AI evals]] are a systematic way to measure and improve AI applications—essentially [[data analytics]] applied to LLM applications
- Evals create metrics to understand what's happening in your AI product and provide a feedback signal for iteration
- Without evals, teams rely on "[[vibe checks]]" which become unmanageable as applications grow
- [[Unit tests]] are only a small part of the eval spectrum—evals also include monitoring, data analysis, and tracking product-specific metrics

### The Error Analysis Process
- Start with [[error analysis]]—looking at traces (logs) of actual user interactions before writing any tests
- Use [[open coding]]: Write free-form notes about the first error you see in each trace, then move on
- The process requires a [[domain expert]] (often a [[product manager]]) who understands the business context
- Aim for at least 100 traces initially, stopping when you reach "[[theoretical saturation]]"—when you stop learning new things

### The Benevolent Dictator Concept
- Appoint one trusted person with [[domain expertise]] to do the open coding—don't let committees slow you down
- This simplifies the process and makes it tractable
- The goal is progress and signal, not perfection

### From Open Codes to Axial Codes
- [[Axial codes]] are categories/labels that group similar open codes together
- Use LLMs to help synthesize and categorize your open codes—this is where AI assists well
- Create actionable categories (e.g., "tour scheduling issues" vs. generic "capability limitations")
- Use a "none of the above" category to catch gaps in your taxonomy

### Building LLM-as-Judge Evaluators
- [[LLM as judge]] uses an LLM to evaluate specific failure modes automatically
- Keep judge outputs binary (pass/fail)—avoid 1-5 scales which are unactionable
- One judge per specific failure mode, not one judge for everything
- Always validate your judge against human labels—measure agreement with a confusion matrix, not just accuracy percentage

### The Eval vs. Vibe Debate
- The debate around evals often stems from different definitions and past negative experiences
- Even products claiming to use "vibes only" (like [[Claude Code]]) are standing on shoulders of extensive evals for base models
- Coding agents are different—developers are both domain experts and users, enabling faster feedback loops
- [[Dogfooding]] is a form of eval, but requires truly visceral engagement, not surface-level testing

### Practical Implementation
- Spend 3-4 days on initial error analysis, then 30 minutes/week maintaining
- Build custom tools to reduce friction in data review—vibe code your own interfaces
- Use LLM judges both in CI/CD tests AND for production monitoring
- Don't write evals for everything—prioritize the pesky, non-obvious failures

### Common Misconceptions
1. "AI tools can do evals automatically without human input"—they can't identify domain-specific problems
2. "You don't need to look at the data"—this is the highest ROI activity
3. "There's one correct way to do evals"—many correct approaches exist based on your context

## Memorable Quotes

> "Evals is a way to systematically measure and improve an AI application, and it really doesn't have to be scary or unapproachable at all. It really is, at its core, data analytics on your LLM application." — Hamel Husain

> "The goal is not to do evals perfectly, it's to actionably improve your product." — Shreya Shankar

> "When you're building an AI application, you just learn a lot. Everyone that does this immediately gets addicted to it." — Hamel Husain

> "You don't want to have evals, a beautiful eval suite, where you can point at it and say, 'Oh, look at my evals.' No, just fix your application, make it better." — Hamel Husain

> "We are not inventing anything. This is a technique that's been used to analyze stochastic systems for ages." — Hamel Husain

> "Evals are the new PRDs... This is the purest sense of what a product requirements document should be." — Lenny Rachitsky

> "People have been burned by evals in the past. People have done evals badly, so then they didn't trust it anymore." — Shreya Shankar

> "You can't figure out your rubrics upfront. People's opinions of good and bad change as they review more outputs." — Shreya Shankar

## Links

- [Maven Course: AI Evals for Engineers and Product Managers](https://maven.com/) (use code LENNYSLIST for 35% off)
- [Hamel's website](https://hamel.dev)
- [Shreya's research: "Who Validates the Validated?"](https://arxiv.org/abs/2401.11149)
- [Braintrust](https://www.braintrust.dev/) - Observability tool shown in demo
- [Phoenix Arize](https://phoenix.arize.com/) - Alternative observability tool
- [Julius AI](https://julius.ai/) - Data science notebook tool
