---
guest: Ryan J. Salva
title: "The role of AI in new product development | Ryan J. Salva (VP of Product at GitHub)"
publish_date: 2022-09-04
youtube_url: https://www.youtube.com/watch?v=awcd3P1DnX4
video_id: awcd3P1DnX4
duration: "1:05:00"
tags:
  - ai
  - product-development
  - innovation
  - github
  - developer-tools
---

# The role of AI in new product development | Ryan J. Salva

## Summary

Ryan J. Salva, VP of Product at GitHub, shares the inside story of how [[GitHub Copilot]] was incubated and launched—from an accidental discovery when [[OpenAI]] nearly took down GitHub's infrastructure by cloning repositories, to becoming one of the most transformative [[developer tools]] in recent history. He discusses how GitHub's R&D team (GitHub Next) operates with [[horizon planning]], the challenges of scaling [[AI products]], navigating [[AI ethics]], and the importance of keeping [[innovation teams]] separate while managing the transition to production teams.

## Key Ideas

### The Origin of Copilot
- GitHub discovered [[OpenAI]] was cloning massive amounts of public code, which led to a collaboration
- They provided data from the [[Arctic Code Vault]]—a snapshot of public repositories preserved for thousands of years in Finland
- The insight: programming languages like [[Python]] and [[JavaScript]] are constrained languages that AI can learn well
- [[Large language models]] trained on code can do translation (English to Python) and prediction

### Innovation Team Structure
- GitHub Next is the [[R&D team]] focused on [[horizon two]] and [[horizon three]] projects
- [[Horizon planning]]: First horizon = next year, second = 3 years, third = 5 years—measured more by ambiguity than calendar dates
- Key principle: "Hire really smart people, attract smart people, and give them the opportunity to be creative"
- Don't expect R&D teams to be beholden to [[engineering fundamentals]] like security, privacy, uptime initially

### Transitioning from R&D to Product
- When there's signal that a solution solves a real problem in a novel way, start [[market testing]]
- Move researchers temporarily to seed the new [[product team]]
- Critical: Replacement must be "in seat" before researchers return—not calendar-based
- The [[product team]] must own the [[roadmap]], not outsource innovation to R&D
- [[Engineering fundamentals]] differentiate R&D from operational product teams

### The Copilot User Experience
- Experimented with different UX: side panels vs inline autocomplete
- Landed on inline gray italicized text as ephemeral suggestions
- [[Response latency]] sweet spot: ~200 milliseconds to maintain developer [[flow state]]
- [[Prompt crafting]] became critical—not just the model, but what you feed it

### AI Ethics Challenges
- Framed Copilot as an "[[AI pair programmer]]"—a useful mental model for behavior guidelines
- If your pair programmer whispers crazy things, you can't focus on work
- Started with no filter, then simple block lists (problematic), now AI models for [[sentiment detection]]
- Partnership with Azure's Responsible AI team for detecting offensive content
- Position: Copilot should [[augment developers]], never replace them

### Portfolio Allocation
- ~5-10% on bold, experimental [[moonshot]] projects
- ~25-30% on [[operations]]—keeping in-market products meeting expectations
- ~60% on [[incremental progress]]—iterative improvements on existing products

## Memorable Quotes

> "As developers, we love to be in that place. I love to be in that place where I'm creating things, where I'm focusing on some product, some piece of software that I'm going to give to my customers, my users. The labor of remembering what's the order of parameters that need to come into a particular API... that's just labor. It's not creating. It's just typing."

> "The first step is to invest in it. The first step is really hire really smart people, attract smart people, and give them the opportunity to be creative. Don't expect anything out of them that is going to turn into a money maker."

> "The criteria for moving researchers back into their R&D team... can't be based on a calendar. It needs to be based on a replacement in seat, who's actually doing the job and has picked up all of the skills necessary."

> "We do not want Copilot to replace anything. We want it to augment. The idea here is really that AI is an enabler for developers to focus on the creative work, to stay in the flow, to be able to move faster."

> "Copilot kind of forces me to think a little bit more about what are the design patterns I'm trying to create? What is the end user experience or the outcomes that I'm trying to drive with my code?"

## Links

- [[GitHub Copilot]]
- [[OpenAI]]
- [[GPT-3]]
- [[Codex]]
- [[Visual Studio Code]]
- [[GitHub Next]]
- [[Arctic Code Vault]]
- Book: *Make It So* (sci-fi UX design)
- Book: *Brief Interviews with Hideous Men* by David Foster Wallace
- Podcast: *The Memory Palace* with Nate DiMeo
- Movie: *Arrival*
