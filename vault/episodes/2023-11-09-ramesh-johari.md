---
guest: "Ramesh Johari"
title: "Marketplace lessons from Uber, Airbnb, Bumble, and more"
publish_date: 2023-11-09
youtube_url: "https://www.youtube.com/watch?v=BVzTfsUMaK8"
duration: "1:23:36"
tags:
  - marketplaces
  - data-science
  - experimentation
  - pricing
  - rating-systems
---

# Marketplace lessons from Uber, Airbnb, Bumble, and more | Ramesh Johari

## Summary

Ramesh Johari, Stanford professor specializing in marketplace design and data science, shares deep insights on building successful marketplaces. The core thesis: marketplaces don't sell products—they sell the removal of friction (transaction costs). Both sides of a marketplace are customers of the platform. Johari argues against thinking of yourself as a "marketplace founder"—instead, focus on solving friction problems first, and marketplace dynamics come later when you achieve scaled liquidity on both sides. The conversation covers the critical role of data science in the marketplace flywheel, why experimentation culture often rewards the wrong behaviors, and how rating systems shape marketplace dynamics.

## Key Ideas

### What Marketplaces Actually Sell
- [[Marketplaces]] don't sell products—they sell the removal of [[transaction costs]] and friction
- Both the supply side (hosts, drivers) AND demand side (guests, riders) are customers of the platform
- The platform's value proposition is reducing the friction of finding, making, and learning from matches

### The Marketplace Data Science Flywheel
- **Finding matches**: Search and recommendation to surface potential partners
- **Making matches**: Helping users decide among options (triaging, ranking)
- **Learning from matches**: [[Rating systems]], feedback loops, passive data collection
- This cycle is powered by [[data science]] and algorithms that continuously improve

### Don't Think of Yourself as a Marketplace Founder
- "A [[marketplace]] business never starts as a marketplace business"
- Without scaled [[liquidity]] on both sides, you're not yet a marketplace
- Focus on solving a specific friction problem first (like oDesk solving remote work trust, or UrbanSitter solving credit card payments for babysitters)
- The litmus test: Do you have scaled liquidity on BOTH sides? If not, you're a startup, not a marketplace yet

### Prediction vs Decision-Making
- [[Machine learning]] optimizes for prediction (finding patterns/correlations)
- Business decisions require [[causal inference]] (understanding what CAUSES outcomes)
- Sending promotions to highest [[LTV]] customers is not the same as sending to customers whose LTV will INCREASE most from the promotion
- "Prediction is inherently about correlation. But when we ask people to make decisions, we're asking them to think about causation."

### Experimentation Culture Problems
- Companies that "test everything" often create risk-averse incentives
- Rewarding "wins" leads to incremental tests and running experiments too long
- Learning should be valued, not just shipping winners
- [[A/B testing]] with "fat tails" suggests: try more risky experiments, run them shorter, increase velocity
- Bayesian approaches can encode past learnings into future experiments

### The Whac-a-Mole of Marketplace Management
- Most marketplace changes create winners AND losers
- Improving one side's experience often degrades the other side's experience
- You're constantly moving attention and inventory around
- Success means the winners you create are more valuable than the losers

### Rating System Design Challenges
- [[Rating inflation]] is endemic—median ratings drift upward over time
- Reciprocity and norming effects drive inflation
- Simple averaging has distributional fairness problems (new entrants are vulnerable)
- Solutions: renorming labels, comparative questions, priors for new users
- The "sound of silence"—unsubmitted ratings contain valuable information

### AI and the Future of Data Science
- AI expands the frontier of hypotheses and possibilities
- This puts MORE pressure on humans, not less
- Human judgment becomes more critical for filtering and prioritizing
- Data literacy is increasingly important for everyone

## Memorable Quotes

> "Marketplaces are a little bit like a game of whac-a-mole... a lot of marketplace management is moving attention and inventory around."

> "They're not selling you rides or rooms. They're selling you the taking away of something—the friction of finding a place to stay, the friction of finding a driver."

> "A marketplace business never starts as a marketplace business, because what we think of as a marketplace business is something which at scale is removing the friction of the two sides finding each other. But when you start, you don't have that scale."

> "Maybe we shouldn't talk about the concept of a marketplace founder. Really there's founders."

> "Prediction is inherently about correlation. But when we ask people to make decisions, we're asking them to think about causation."

> "Learning is a win. And I feel that that's a cultural thing fundamentally."

> "You have to pay to learn... If we use the language of winners and losers, we're implicitly saying we wasted time when we ran an A/B test on a loser."

> "Many of the changes that are most consequential create winners and losers. And rolling with those changes is about recognizing whether the winners you've created are more important to your business than the losers you've created in the process."

> "Slow down. I just don't think we slow down to develop meaningful mental models of the things we're doing."

## Links

- [YouTube Video](https://www.youtube.com/watch?v=BVzTfsUMaK8)
- [Full Transcript](../episodes/ramesh-johari/transcript.md)

## Related Concepts

- [[marketplaces]]
- [[transaction costs]]
- [[two-sided markets]]
- [[liquidity]]
- [[network effects]]
- [[data science]]
- [[machine learning]]
- [[A/B testing]]
- [[experimentation]]
- [[causal inference]]
- [[rating systems]]
- [[disintermediation]]
- [[pricing]]
- [[search and discovery]]
- [[flywheel]]
- [[LTV]]
- [[Bayesian statistics]]
