---
guest: Aishwarya Naresh Reganti + Kiriti Badam
title: "Why most AI products fail: Lessons from 50+ AI deployments at OpenAI, Google & Amazon"
date: 2026-01-11
url: https://www.youtube.com/watch?v=z7T1pCxgvlA
duration: "1:26:22"
tags:
  - episode
expertise_areas:
  - AI product development
  - Enterprise AI deployment
  - Machine learning engineering
  - Product management for AI
---

## Summary

Aishwarya Naresh Reganti and Kiriti Badam share lessons from 50+ enterprise AI product deployments across OpenAI, Google, Amazon, and Databricks. They explain why [[AI]] products fundamentally differ from traditional software—due to non-determinism and the agency-control tradeoff—and introduce their Continuous Calibration/Continuous Development (CC/CD) framework for building reliable AI products. The conversation covers why [[evals]] are misunderstood, why leaders must rebuild their intuitions, and why "pain is the new moat" for companies building in the AI era.

## Key Ideas

- **AI products have two fundamental differences**: Non-determinism (unpredictable inputs AND outputs since users can express intent in infinite ways and LLMs are probabilistic) and the agency-control tradeoff (every decision delegated to AI means relinquished control). These require a fundamentally different [[product-development]] approach. [[AI]] [[product-strategy]]

- **Start with high control, low agency**: Begin with AI that suggests rather than acts autonomously, then gradually increase agency as the system earns trust. Example: customer support starts with routing → copilot suggestions → end-to-end resolution. This prevents catastrophic failures while building behavioral understanding. [[product-management]] [[risk-management]]

- **The CC/CD framework (Continuous Calibration/Continuous Development)**: Scope capability → curate data → set up application → design evaluation metrics → deploy → analyze behavior → spot error patterns → apply fixes → design newer metrics. The key insight: your initial dataset is never comprehensive enough—users will behave in unexpected ways. [[product-development]] [[iteration]]

- **Evals are overrated AND misunderstood**: The term has become semantically diffused—data labelers, PMs, and engineers all mean different things. Evals only catch errors you anticipated; production monitoring catches emerging patterns. You need both, but neither is a cure-all. [[AI]] [[metrics]]

- **Leaders must rebuild their intuitions**: CEO of Rackspace blocks 4-6 AM daily for "catching up with AI" and does weekend vibe coding sessions. Leaders can't rely on decade-old intuitions—they must get hands-on to guide decisions effectively. The biggest predictor of AI success is whether the CEO uses AI tools daily. [[leadership]] [[learning]]

- **Problem-first, not tool-first**: In the rush to adopt AI, companies forget to understand the actual problem. "Building is really cheap today. Design is more expensive." 80% of AI engineers' time should be understanding workflows, not building fancy models. [[product-strategy]] [[customer-research]]

## Memorable Quotes

> "You don't know how the user might behave with your product, and you also don't know how the LLM might respond to that. So you're now working with an input, output, and a process. You don't understand all the three very well." — Aishwarya Naresh Reganti [[AI]] [[product-development]]

> "Every time you hand over decision-making capabilities to agentic systems, you're kind of relinquishing some amount of control on your end... you want to make sure that the agent has earned that ability or has built up trust over time." — Aishwarya Naresh Reganti [[AI]] [[risk-management]]

> "It's not about being the first company to have an agent among your competitors. It's about have you built the right flywheels in place so that you can improve over time." — Aishwarya Naresh Reganti [[product-strategy]] [[competitive-advantage]]

> "Leaders have to get back to being hands-on... you must be comfortable with the fact that your intuitions might not be right and you probably are the dumbest person in the room and you want to learn from everyone." — Aishwarya Naresh Reganti [[leadership]] [[learning]]

> "If someone's selling you one-click agents, it's pure marketing... To replace any critical workflow or to build something that can give you significant ROI, it easily takes four to six months of work." — Aishwarya Naresh Reganti [[AI]] [[product-development]]

> "Pain is the new moat. Successful companies right now building in any new area, they are going through the pain of learning this, implementing this and understanding what works and what doesn't work." — Kiriti Badam [[competitive-advantage]] [[learning]]

> "AI is just a tool. Implementation is going to be ridiculously cheap in the next few years. So really nail down your design, your judgment, your taste." — Aishwarya Naresh Reganti [[AI]] [[product-strategy]]

> "There's no guarantee that [evals] is the only problem that you're going to see. You still need production monitoring to actually catch different kinds of problems that you might encounter." — Kiriti Badam [[AI]] [[metrics]]

## Links

- [Episode transcript](https://www.lennysnewsletter.com/p/what-openai-and-google-engineers-learned)
- [LevelUp Labs](https://levelup-labs.ai/)
- [Aishwarya's GitHub - Awesome Generative AI Guide](https://github.com/aishwaryanr/awesome-generative-ai-guide)
- [Aishwarya on LinkedIn](https://www.linkedin.com/in/areganti)
- [Kiriti on LinkedIn](https://www.linkedin.com/in/sai-kiriti-badam)
- [Maven course: Building Agentic AI Applications](https://bit.ly/3V5XJFp)
