---
guest: Nicole Forsgren
title: "How to measure AI developer productivity in 2025"
youtube_url: https://www.youtube.com/watch?v=SWcDfPVTizQ
publish_date: 2025-10-19
duration: "1:07:48"
---

# How to measure AI developer productivity in 2025 | Nicole Forsgren

## Summary

Nicole Forsgren, creator of the [[DORA metrics]] and [[SPACE framework]], discusses how to measure [[developer productivity]] in the age of AI. She argues that traditional metrics like [[lines of code]] are now even more problematic because AI tools make them easy to game. Her core thesis is that while AI accelerates coding, developers aren't speeding up as much as expected because they still face broken builds, unreliable tools, and new bottlenecks. She introduces her new book "Frictionless" which outlines a seven-step process for improving [[developer experience]] and emphasizes that [[flow state]], [[cognitive load]], and [[feedback loops]] remain critical factors even as AI transforms how code is written.

## Key Ideas

- **[[DevEx]] is broader than [[productivity]]**: [[Developer experience]] encompasses satisfaction, [[flow state]], [[cognitive load]], and [[feedback loops]] - not just output metrics. When DevEx is poor, even the best tools and processes fail.

- **Most [[productivity metrics]] are misleading**: [[Lines of code]] was always a bad metric, but now it's "blown out of the water" because AI generates verbose code easily. If the goal is more lines, you can prompt an AI to write unnecessarily long code, introducing [[technical debt]].

- **[[DORA metrics]] need context**: The four DORA metrics (deployment frequency, lead time, MTTR, change fail rate) still work for assessing pipeline speed and stability, but can't be blindly applied. AI has changed [[feedback loops]] to be much faster and earlier in the development process.

- **[[SPACE framework]] remains relevant**: Unlike prescriptive metrics, SPACE is a framework covering Satisfaction, Performance, Activity, Communication/Collaboration, and Efficiency/Flow. Forsgren suggests adding "Trust" as a dimension given AI's non-deterministic nature.

- **AI changes how we think about [[flow state]]**: Traditional [[deep work]] required 2-hour blocks to get into flow. With AI, work becomes interrupt-driven (prompt → review → iterate). However, some engineers have built workflows that leverage fast [[feedback loops]] to maintain flow while delegating to multiple agents.

- **45-minute work blocks may become viable**: AI can help developers get back into context faster by "reminding us of context and generating diagrams of the system," potentially making shorter work sessions productive.

- **[[Code review]] becomes more critical**: With AI writing code, developers must evaluate for hallucinations, reliability, and style consistency. Trust is now "very, very front of mind" in ways it wasn't when compilers were deterministic.

- **Start with listening, not tools**: Before implementing solutions, conduct a "listening tour" - ask developers to walk through their day and identify friction points. Often you'll find low-lift improvements or unnecessarily complex processes.

- **Signs your team has room to improve**: Constantly breaking builds, flaky tests, difficulty switching between projects, high onboarding costs when switching teams internally.

- **Speed alone isn't enough**: "We can ship trash faster every single day. We need strategy and really smart decisions to know what to ship." [[Product management]] skills are essential to ensure teams are building the right things.

- **Seven-step [[DevEx]] improvement process**: (1) Start the journey with listening tours, (2) Get a quick win, (3) Use data to optimize, (4) Decide strategy and priority, (5) Sell your strategy, (6) Drive change at your scale, (7) Evaluate progress and show value.

- **Surveys over instrumentation for beginners**: If just starting [[DevEx]] work, surveys provide fast signal on the landscape. Ask developers to pick their top 3 barriers to productivity and how often each affects them.

- **Measure satisfaction, not happiness**: Happiness is too broad (influenced by work, family, hobbies). Satisfaction with specific tools and processes gives actionable signal.

- **Frame metrics to your audience**: For leadership focused on market share, emphasize speed-to-customer. For profit-margin concerns, quantify cost savings. Use the language your leadership uses (productivity, velocity, transformation).

## Memorable Quotes

> "Most productivity metrics are a lie. If the goal is more lines of code, I can prompt something to write the longest piece of code ever. It's just too easy to game that system."

> "We can ship trash faster every single day. We need strategy and really smart decisions to know what to ship."

> "Happy devs make happy code. They write better programs, they do better work, they're better team members and collaborators."

> "Hindsight is 20/20, but it's also really dumb. If we made the best decision we could at the time with the information that we had available, then it is what it is."

> "Now, we can also make a 45-minute work block useful because getting into the flow is actually kind of handed off, at least in part, to the machine."

## Links

- Book: [developerexperiencebook.com](https://developerexperiencebook.com)
- Nicole's website: [nicolefv.com](https://nicolefv.com)
- Previous book: [[Accelerate]]
- New book: Frictionless: 7 Steps to Remove Barriers, Unlock Value, and Outpace Your Competition in the Age of AI
- Co-author: Abi Noda (DX, acquired by Atlassian)
