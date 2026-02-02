---
guest: Ronny Kohavi
title: "The ultimate guide to A/B testing | Ronny Kohavi (Airbnb, Microsoft, Amazon)"
youtube_url: https://www.youtube.com/watch?v=hEzpiDuYFoE
publish_date: 2023-07-27
duration: "1:23:08"
tags:
  - a-b-testing
  - experimentation
  - data-driven
  - metrics
  - growth
---

# The ultimate guide to A/B testing | Ronny Kohavi (Airbnb, Microsoft, Amazon)

## Summary

Ronny Kohavi, considered one of the world's leading experts on [[A/B testing]] and [[experimentation]], shares decades of insights from building experimentation platforms at [[Amazon]], [[Microsoft]], and [[Airbnb]]. He discusses why most ideas fail (66-92% depending on the organization), how to build [[trust]] in experimentation results, the importance of the [[Overall Evaluation Criterion]] (OEC), and why [[Twyman's law]]—if a result looks too good to be true, it probably is—should guide your analysis. Ronny emphasizes that experimentation isn't just about optimization; it's about making better decisions and avoiding shipping features that hurt users or the business.

## Key Ideas

- **Most ideas fail**: At [[Microsoft]], ~66% of experiments fail. At [[Bing]] (a more optimized product), 85% fail. At [[Airbnb]] search, 92% of experiments failed to improve key metrics. This humbling reality should inform how teams approach product development.

- **Test everything**: Every code change should be in an experiment because even small bug fixes can have surprising, unexpected impacts. The marginal cost of running experiments should approach zero with a good [[experimentation platform]].

- **[[Overall Evaluation Criterion]] (OEC)**: Define what you're optimizing for carefully. It's not just about [[revenue]]—you need countervailing metrics that protect the [[user experience]]. The OEC should be causally predictive of [[lifetime value]].

- **[[Sample ratio mismatch]]**: If your 50/50 experiment shows even 50.2/49.8 with a million users, something is likely wrong. About 8% of experiments at Microsoft suffered from this issue. Common causes include bots hitting control/treatment differently and data pipeline issues.

- **[[P-value]] misconceptions**: A P-value of 0.05 doesn't mean there's a 95% chance your treatment is better. When your base success rate is only 8% (like Airbnb search), a statistically significant result at P<0.05 has a 26% chance of being a [[false positive]].

- **[[Twyman's law]]**: If any figure looks interesting or different, it's usually wrong. When you see a 10% improvement but normal movement is under 1%, hold the celebration and investigate first. Nine out of ten times, a surprising result has a flaw.

- **Big redesigns usually fail**: Full redesigns rarely work. Instead, decompose changes using [[OFAT]] (one-factor-at-a-time) methodology. Of 17 changes bundled together, maybe 4 are good ideas—launch those incrementally.

- **When to start experimenting**: You need at least tens of thousands of users for statistics to work. At 200,000 users, "the magic starts happening"—you can detect smaller effects and test everything systematically.

- **Portfolio approach**: Allocate ~80% of experiments to incremental improvements and ~20% to high-risk, high-reward bets. Be ready for most big bets to fail, but when they win, they're home runs.

- **Institutional learning**: Document surprising experiments (both positive and negative). Run quarterly meetings reviewing the most interesting results. Build searchable experiment archives so teams can learn from thousands of past experiments.

- **[[Variance reduction]]**: Speed up experiments by capping extreme metric values (e.g., cap nights booked at 30 days) or using pre-experiment data to adjust results (CUPED method).

## Memorable Quotes

> "If you go for something big, try it out, but be ready to fail 80% of the time."

> "We are often humbled by how bad we are at predicting the outcome of experiments."

> "The experimentation platform is the safety net and it's an oracle."

> "If something is not statistically significant, that's a no-ship, because you've just introduced more code. There is a maintenance overhead to shipping your stuff."

> "Many of these small insights lead to fundamental insights about which areas to go, some strategies we should take, some things we should develop."

> "I personally believe [Airbnb] could have been a lot bigger and a lot more successful if it had run more controlled experiments."

> "If in peace time you're wrong two-thirds to 80% of the time, why would you suddenly be right in wartime?"

## Links

- [Trustworthy Online Controlled Experiments (Book)](https://www.amazon.com/Trustworthy-Online-Controlled-Experiments-Practical/dp/1108724264)
- [Good UI - A/B Testing Patterns](https://goodui.org)
- [Ronny's Maven Course](https://maven.com/ronny-kohavi)
- [[episodes/ronny-kohavi/transcript|Full Transcript]]
