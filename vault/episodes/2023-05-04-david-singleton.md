---
guest: David Singleton
title: "Building a culture of excellence | David Singleton (CTO of Stripe)"
date: 2023-05-04
url: https://www.youtube.com/watch?v=F0_IKKY3HCk
duration: "1:30:00"
tags:
  - episode
expertise_areas:
  - engineering leadership
  - developer productivity
  - product culture
  - hiring
  - reliability engineering
---

# Building a culture of excellence | David Singleton (CTO of Stripe)

## Summary

David Singleton, CTO of Stripe, shares how the company builds a culture of engineering excellence through deliberate practices and operating principles. He explains Stripe's unique approach to hiring (patience, personal connections, rigorous references), their "users first" and "meticulous in craft" operating principles, and specific practices like [[friction logging]], [[engineercations]], and [[walk the store]] reviews. David also discusses how Stripe maintains 99.999% uptime while deploying code every 45 minutes, their approach to developer productivity, and how they're integrating AI tools into their workflow.

## Key Ideas

### Co-create products with early users
Stripe develops products by identifying the right early users and building alongside them through shared Slack channels and frequent demos. For Stripe Billing, they partnered with companies like Figma and Slack who were pushing boundaries, only expanding to broader audiences once the alpha group was "super, super happy." This ensures [[product-market fit]] through deep [[user feedback]] loops rather than assumptions.

### Friction logging as systematic practice
[[Friction logging]] involves putting yourself in a specific user's shoes, going through the product end-to-end, and making meticulous notes on pain points. It's used across functions at Stripe, with most product teams running regular friction logs. The process includes praising what's good (recognition opportunity) and tagging relevant people for action items. This operationalizes the "meticulous in craft" [[operating principles|operating principle]].

### Engineercations for leadership context
David clears 3-4 days to join a team, pick up a small feature, and ship it to production—experiencing the exact developer workflow. He keeps a [[friction logging|friction log]] during this time, which informs prioritization decisions for the next year. Engineering managers are advised to do this within their first quarter and annually thereafter. The name comes from treating it like vacation: declining all meetings to have a "maker schedule."

### References reveal thousands of hours of signal
Interview processes typically provide 8 hours of exposure to a candidate. [[References]], however, represent thousands of hours of direct working experience. Stripe takes references very seriously late in the hiring process, asking smart questions to extract real signal. For leadership hiring, David asks candidates which leader they admire most, then follows up with: "What development feedback would you give them?"

### Trust requires conscious delegation
Hiring the right people enables [[delegation]], but trust must be given generously at first since new hires have no track record yet. David works to "delegate sometimes a little bit more than I'm comfortable with, because that's the only way to really operate at significant scale." Sometimes this means hiring someone into a smaller role first; other times it means providing heavy support while trusting them with a big role.

### Developer productivity compounds through small changes
Stripe deploys to production in ~45 minutes with automated testing and monitoring. Small improvements like "auto-merge" (tick a box and the system merges after review) and a "crying octopus" emoji button for reporting papercuts in developer tools have compounded into significant productivity gains. The distributed test/deploy environment is actually Stripe's largest internal system.

## Memorable Quotes

> "There's actually more code in the jobs that serve the Stripe API to handle those edge cases than in the actual main flow."
> — on how [[meticulous craft]] manifests in error messages that link to relevant docs

> "The way we think about product development at Stripe, it really is to find the correct set of early users to kind of co-create the product with."
> — on [[product development]] philosophy

> "If you put someone through an interview process, you've probably spent what, eight hours total with them? If you talk to people that actually have worked with them before, you're probably benefiting from thousands of hours of direct experience."
> — on the value of [[references]] in [[hiring]]

> "I'm always working hard to delegate sometimes a little bit more than I'm comfortable with, because that's the only way to really operate at significant scale."
> — on [[delegation]] and [[trust]]

> "How you show up really does set the culture that is around you."
> — on [[leadership]] and modeling [[operating principles]]

> "We put a little button in every single developer tool at Stripe. It is an emoji of an octopus that is crying. If you click it, it makes it possible to just type in what's gone wrong."
> — on frictionless feedback loops for [[developer productivity]]

> "Almost anything that you talk about is a value. Being a value matters, but you need to have a practice behind that. That means that the value becomes real for everyone."
> — on operationalizing [[operating principles]]

## Links

- [Episode on YouTube](https://www.youtube.com/watch?v=F0_IKKY3HCk)
- [@DPS on Twitter](https://twitter.com/DPS)
- [David's blog](https://blog.singleton.io)
- [Stripe Friction Log Template](https://stripe.com/blog/friction-logs) (referenced in episode)
