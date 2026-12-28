---
title: "Distill – Jürgen Brandstetter, PhD"
description: "Distill used AI to write profiles of people and companies. I built the eval system that catches regressions."
url: https://brandstetter.io/projects/distill/
---

![Distill website](https://brandstetter.io/images/projects/site-distill-web.webp)

# Distill

Evals that make sure AI-written profiles don’t get worse.

[Distill](https://distill.com/) was started by Russ Heddleston, co-founder of DocSend, and Tim Su. When I worked with them, it used AI to write detailed profiles of people and companies, for example from a LinkedIn link. Today, Distill does outreach for founders and busy leaders.

## The problem

An AI writes every profile from a prompt. If you improve the prompt for one profile, others can quietly get worse, and nobody notices, because nobody reads them all again.

## What I built

Mostly the eval system. It checks after a prompt change whether the generated profiles have regressed.

I knew the problem from [amy.app](https://brandstetter.io/projects/amy/). There, a prompt change could also break content that we had already approved.

**Project Link:** <https://distill.com/>\
**Company:** Distill\
**My Job:** AI Engineer (consultant)\
**My Age:** 37

## Technologies Used

- LLMs that write the profiles
- An eval system that compares the profiles after a prompt change

## Read more

- [What 227,824 cold messages say about reply rates](https://distill.com/articles/cold-outreach-reply-rates) (Distill)
- [Tim Su on Distill before the launch](https://news.ycombinator.com/item?id=40233072) (Hacker News, 2024)
