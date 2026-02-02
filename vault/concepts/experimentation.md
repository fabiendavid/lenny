---
tags: [concept]
aliases: ["A/B testing", "experiments", "testing", "experiment design", "controlled experiments"]
---

# Experimentation

## Overview

Experimentation is the scientific engine of product development—and the humbling truth it reveals is that most of our ideas are wrong. Ronny Kohavi, who built experimentation platforms at Microsoft, Amazon, and Airbnb, shares the sobering data: 66% of experiments fail at Microsoft, 85% at Bing, and 92% at Airbnb search. This isn't a failure of teams—it's a fundamental feature of innovation. The companies that win are the ones that embrace this uncertainty systematically rather than pretending they can predict outcomes.

The infrastructure matters enormously. Kohavi argues that every code change should be in an experiment because even small bug fixes can have surprising impacts—but this only works when the marginal cost of running experiments approaches zero. He introduces Twyman's Law as a critical guardrail: if any figure looks interesting or different, it's usually wrong. When you see a 10% improvement but normal movement is under 1%, investigate before celebrating. Nine out of ten times, a surprising result has a flaw.

Where practitioners diverge is on what experimentation should optimize for. Ramesh Johari from Stanford warns that companies that "test everything" often create perverse incentives: rewarding "wins" leads to incremental tests and running experiments too long. Learning should be valued, not just shipping winners. Archie Abrams at Shopify takes this further with long-term holdouts—automatically checking experiments at 3, 6, 9, and 12 months. His finding is striking: 30-40% of experiments showing short-term lift produce no incremental long-term value. Most short-term wins are pull-forward effects rather than true growth.

Eric Ries crystallizes the philosophical foundation: "If you can't fail, you can't learn." Founders who psychologically cannot admit something isn't working cannot learn. Experimentation exists not to prove you're right, but to find out if you're wrong while there's still time to do something about it. Sean Ellis bridges theory and practice with a critical insight: the blend of qualitative and quantitative research leads to much better tests. At LogMeIn, his team couldn't improve download conversion until they asked users why—and learned "this seemed too good to be true."

The consensus across experts: experimentation is less about optimization tactics and more about building organizational humility. Portfolio thinking helps—allocate 80% to incremental improvements and 20% to high-risk bets. Document surprising results. Run quarterly reviews. Build searchable archives. But above all, remember that the goal isn't to be right—it's to learn faster than the competition.

## Key Voices

### Ronny Kohavi — [[2023-07-27-ronny-kohavi|The ultimate guide to A/B testing]]
> "We are often humbled by how bad we are at predicting the outcome of experiments."

> "If something is not statistically significant, that's a no-ship, because you've just introduced more code. There is a maintenance overhead to shipping your stuff."

### Archie Abrams — [[2024-03-31-archie-abrams|How Shopify grows]]
> "In the 30 to 40% range... Unfortunately, I think that's brutal. Probably more common than we like to believe." — On how often short-term experiment wins show no long-term lift

### Eric Ries — [[2023-10-29-eric-ries|Reflections on a movement]]
> "If you can't fail, you can't learn."

### Ramesh Johari — [[2023-11-09-ramesh-johari|Marketplace lessons from Uber, Airbnb, Bumble]]
> "Learning is a win. And I feel that that's a cultural thing fundamentally."

> "You have to pay to learn... If we use the language of winners and losers, we're implicitly saying we wasted time when we ran an A/B test on a loser."

### Sean Ellis — [[2024-09-05-sean-ellis|The original growth hacker reveals his secrets]]
> "The blend of qualitative and quantitative research leads to much better tests."

## Backlinks

- [[2023-12-01-inbal-s]]
- [[2022-07-31-crystal-w]]
- [[2024-09-05-sean-ellis]]
- [[2023-07-27-ronny-kohavi]]
- [[2023-01-19-ravi-mehta]]
- [[2023-11-09-ramesh-johari]]
- [[2025-12-21-peter-deng]]
- [[2023-09-24-nilan-peiris]]
- [[2025-08-09-nick-turley]]
- [[2025-05-22-mayur-kamat]]
- [[2024-12-22-marc-benioff]]
- [[2024-03-10-marty-cagan]]
- [[2023-02-12-lauryn-isford]]
- [[2024-08-08-joe-hudson]]
- [[2024-12-15-jackson-shuttleworth]]
- [[2023-04-02-hila-qu]]
- [[2025-06-12-gibson-biddle]]
- [[2025-09-14-ethan-smith]]
- [[2023-10-29-eric-ries]]
- [[2023-08-10-christopher-miller]]
- [[2024-08-04-brian-tolkin]]
- [[2023-11-12-brian-chesky]]
- [[2022-11-06-ben-williams]]
- [[2023-08-13-austin-hay]]
- [[2024-03-31-archie-abrams]]
- [[2023-12-07-anuj-rathi]]
- [[2024-10-17-anneka-gupta]]
- [[2025-10-05-albert-cheng]]
- [[2022-09-15-adam-grenier]]
- [[2025-01-19-elena-verna]]
