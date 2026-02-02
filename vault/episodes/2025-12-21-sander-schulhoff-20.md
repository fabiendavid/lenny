---
guest: "Sander Schulhoff"
title: "Why securing AI is harder than anyone expected and guardrails are failing"
source: "Lenny's Podcast"
type: episode
publish_date: 2025-12-21
duration: "1:32:41"
youtube_url: "https://www.youtube.com/watch?v=J9982NLmTXg"
tags:
  - ai-security
  - prompt-injection
  - jailbreaking
  - red-teaming
  - adversarial-robustness
  - llm
  - ai-agents
  - cybersecurity
---

# Why securing AI is harder than anyone expected and guardrails are failing

## Summary

Sander Schulhoff, AI researcher and HackAPrompt CEO, delivers a sobering assessment of the AI security landscape. He argues that AI guardrails fundamentally don't work—the attack space is essentially infinite, humans can bypass any defense in under an hour, and the AI security industry is selling false confidence. The only reason massive AI attacks haven't occurred is early adoption, not actual security. As agents gain real-world capabilities, the risks become severe. Schulhoff recommends focusing on classical cybersecurity fundamentals, proper data permissioning, and frameworks like CaMeL rather than relying on guardrails.

## Key Ideas

### The Fundamental Insecurity of LLMs
- [[Prompt injection]] occurs when users trick AI applications into ignoring developer instructions
- [[Jailbreaking]] is when users manipulate a model directly to output forbidden content
- Both attacks exploit the same vulnerability: [[transformers]] and transformer-adjacent architectures are inherently susceptible
- The attack space equals all possible prompts—approximately 1 followed by a million zeros for GPT-5

### Why Guardrails Fail
- [[AI guardrails]] are LLMs trained to classify inputs/outputs as valid or malicious
- The "99% effective" claims are meaningless against an essentially infinite attack space
- Human attackers break 100% of defenses in 10-30 attempts
- Automated systems achieve ~90% success with orders of magnitude more attempts
- Adding guardrails doesn't dissuade determined attackers
- [[Prompt-based defenses]] are the worst of all—completely ineffective since early 2023

### The AI Security Industry Problem
- [[Automated red teaming]] works too well—it finds attacks on any system, which isn't novel
- Companies report [[adversarial robustness]] using static evaluations, not adaptive attacks
- Many guardrail providers fabricate statistics or don't work on non-English languages
- If [[frontier labs]] (OpenAI, Anthropic, Google) can't solve this, enterprise vendors can't either

### Real-World Consequences Are Coming
- [[AI agents]] that take actions create genuine damage potential (database access, email sending, financial transactions)
- [[AI-powered browsers]] can be tricked by malicious webpage content to exfiltrate user data
- [[Robotics]] powered by VLMs introduce physical safety risks
- The only protection so far is that AI capabilities haven't been powerful enough

### What Actually Works
- **Simple chatbots**: If your AI only answers questions and can't take actions, prompt injection isn't a real threat
- **Classical [[cybersecurity]]**: Proper data permissioning, containerization, and access controls
- **[[CaMeL]] framework**: Restrict agent permissions based on user request scope (read-only when summarizing, no send when not requested)
- **Threat modeling**: Assume the AI is a malicious actor—what's the worst it could do with its permissions?
- **Education**: Understanding the AI/cybersecurity intersection is more valuable than buying products

### The Career Intersection
- The most important security jobs combine [[cybersecurity]] + [[AI security]] expertise
- AI researchers understand what models can do; security professionals understand permissioning
- Neither alone can solve the problem

### Future Outlook
- Market correction coming for guardrails and automated red teaming companies
- No meaningful progress on adversarial robustness expected in the next year
- Real-world harms from AI agents will start occurring
- Human-in-the-loop solutions conflict with market demand for autonomous AI

## Memorable Quotes

> "Guardrails do not work. I'm going to say that one more time. Guardrails do not work. If someone is determined enough to trick GPT-5, they're going to deal with that guardrail. No problem."

> "You can patch a bug, but you can't patch a brain. If you find some bug in your software and you go and patch it, you can be maybe 99.99% sure that bug is solved. Try to do that in your AI system. You can be 99.99% sure that the problem is still there."

> "Not only do you have a God in the box, but that God is angry, that God is malicious, that God wants to hurt you. Can we control that malicious AI and make it useful to us and make sure nothing bad happens?"

> "The only reason there hasn't been a massive attack yet is how early the adoption is, not because it's secured." — Alex Komoroske

> "When these guardrail providers say, 'We catch everything,' that's a complete lie."

> "If the smartest AI researchers in the world can't solve this problem, why do you think some random enterprise who doesn't really even employ AI researchers can?"

## Links

- [HackAI Course](https://hackai.co) - Sander's AI security course on Maven
- [Sander on Twitter](https://twitter.com/sanderschulhoff) - @sanderschulhoff
- [[Learn Prompting]] - Sander's comprehensive guide on prompt engineering
- [Constitutional Classifiers](https://www.anthropic.com) - Anthropic's approach to CBRN defense
- [CaMeL Paper](https://research.google) - Google's framework for permission-restricted agents
