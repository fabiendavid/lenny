---
guest: "Keith Coleman & Jay Baxter"
title: "An inside look at X's Community Notes"
publish_date: 2025-02-27
youtube_url: "https://www.youtube.com/watch?v=8dgyqYHLcCI"
duration: "1:47:58"
tags:
  - episode
  - community-notes
  - misinformation
  - crowdsourcing
  - small-teams
  - product-principles
  - machine-learning
  - twitter
  - x
---

# An inside look at X's Community Notes

## Summary

Keith Coleman (VP of Product) and Jay Baxter (founding ML engineer) share the inside story of building Community Notes at Twitter/X—a crowdsourced system that adds context to potentially misleading posts. They reveal how a small "Thermal" team of just 5 people built an industry-changing product by sticking to radical principles: full transparency (open source code and data), no internal override buttons, and an algorithm that only shows notes when people who normally disagree find them helpful. The episode covers the bridging-based algorithm that emerged from an internal ML competition, how to run autonomous startup-like teams within large companies, lessons from working under Elon Musk's lean operating model, and why the product survived four different leadership eras at Twitter/X.

## Key Ideas

### Community Notes Algorithm
- The system uses a [[bridging-based algorithm]] that requires agreement from people who typically disagree in the past
- Uses [[matrix factorization]] trained with gradient descent; notes must score above 0.4 threshold on a normalized scale
- Only ~8% of proposed notes actually get shown—quality bar is intentionally very high
- Notes matching images/videos automatically apply to all posts containing the same media
- The algorithm is fully [[open source]]—anyone can download the code and 500GB of data to replicate results

### Thermal Teams / Small Team Operations
- [[Thermal teams]] are startup-like units within larger companies with key attributes:
  - One clear driver/founder of the project
  - One senior decision-maker outside the team (in Keith's case: Elon)
  - 100% focus—no split attention across projects
  - Freedom from standard processes like [[OKRs]]
  - Team members self-select to join (not assigned)
- Started with just 5 people: backend, frontend, ML, design, and research
- Run entire project coordination off a single Google Doc—no Jira, no Asana
- Set goals dynamically based on what matters most, not quarterly cycles

### Product Principles That Enabled Trust
- [[Transparency]]: All code and data is public; anyone can audit and verify
- No override button: The company cannot manually change a note's status
- [[Voice of the people]]: Notes represent community consensus, not company editorial decisions
- Open to all humanity: Contributors are randomly selected; no curated journalist panels
- [[Anonymity enables honesty]]: People cross partisan lines more freely when pseudonymous

### Working at X Under Elon
- Elon's "fork in the road" email created [[opt-in culture]]—people self-selected to stay
- Much leaner teams than traditional companies, but faster execution
- Example: Spaces scaled to millions of concurrent users in 2-3 weeks (would have taken a year at Twitter 1.0)
- Strong sense of [[ownership]]—everyone feels responsible for the whole product
- "Deleting code is more important than writing it"—forced simplification under resource constraints

### Impact and Results
- ~95,000 notes in 2024 seen approximately 30 billion times (doubled from prior year)
- Nearly 1 million contributors worldwide
- Median time from post to note showing: 5 hours during major events (vs. 2-4 days for traditional fact-checking)
- Notes reduce engagement (likes/reposts) by 30-40% in A/B tests
- Total reposts drop 50-60% after notes appear (network effect)
- Authors become 80% more likely to delete posts after being noted

### Lessons on Building Controversial Products
- Prove the product at every step before proposing expansion
- Started with Figma mockups → MTurk tests → 1,000 person pilot → US-wide → global
- Let skeptics see results rather than trying to convince them with strategy docs
- Product survived four different CEOs because it consistently delivered helpful results
- Low ego approach: "I feel more attached to the product being helpful than to anything else"

## Memorable Quotes

> "We actually look for agreement from people who have disagreed in the past. And what we see is when people actually have that sort of surprising agreement, that's what makes the notes so neutral and accurate and well-written."
> — Jay Baxter

> "Every post is eligible for notes. We shouldn't exempt Elon. We shouldn't exempt government figures. Everyone, even advertisers, can get notes."
> — Keith Coleman

> "The more people you manage or the larger your scope is, the more impact you have—I definitely do not think that is true."
> — Keith Coleman

> "Deleting code is more important than writing it a lot of the time."
> — Jay Baxter

> "Society often feels really polarized... but actually Community Notes shows you people really can agree on quite a lot. Even on super controversial topics related to politics, there's a lot of agreement—that's why notes work."
> — Keith Coleman

> "If I were to start a company, it would be even leaner than I would've made it before. I've been amazed with just how much the team is able to accomplish with a small group—and I think because of a small group."
> — Keith Coleman

> "We live or die based on the quality of the notes at the end of the day."
> — Jay Baxter

## Links

- **Episode**: [YouTube](https://www.youtube.com/watch?v=8dgyqYHLcCI)
- **Community Notes**: [x.com/communitynotes](https://x.com/communitynotes)
- **Keith Coleman on X**: [@KeithColeman](https://x.com/KeithColeman)
- **Jay Baxter on X**: [@_JayBaxter_](https://x.com/_JayBaxter_)
- **Community Notes GitHub**: Public repository with algorithm code and data
- **Supernotes Project**: External research collaboration using LLMs to generate note variants
