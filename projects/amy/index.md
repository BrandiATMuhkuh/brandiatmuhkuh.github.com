---
title: "amy.app – Jürgen Brandstetter, PhD"
description: "amy.app: an AI maths tutor that finds the gap behind a mistake. I was co-founder and CTO."
url: https://brandstetter.io/projects/amy/
---

![amy.app website: The AI tutor making maths easy](https://brandstetter.io/images/projects/site-amy-web.webp)

# amy.app

My AI maths tutor, from before AI was cool.

**TL;DR:** An AI maths tutor that finds out why you got it wrong. I was co-founder and CTO. We built our own maths language and compiler for it, and grew from Auckland to around 25 people.

[Amy](https://www.amy.app/) was my start-up. I co-founded it in New Zealand, was the CTO, and we did AI before it was cool.

Amy is a private maths tutor in a chat. When a student makes a mistake, Amy looks for the reason. A mistake in calculus often comes from algebra that was forgotten years ago. Amy teaches the missing piece, checks it, and then goes on.

[Video: Amy explainer](https://www.youtube.com/watch?v=5a1HIjHe2W0)

## What we built

- Our own maths AI, with its own language and compiler. Language models couldn’t do maths reliably at the time.
- About 25,000 exercises, written and checked by people. Each has a step-by-step solution and the typical mistakes. You can still [browse them](https://curriculum.amy.app/ToM).
- A real-time editor for 100,000+ items, in which several people could work at once.
- A content build that went from 2 days to real time.
- A version for publishers and learning platforms, and later [an SAT tutor](https://sat.amy.app/) for students.

![Amy’s SAT tutor: Master the SATs with affordable personalized 1-on-1 tutoring](https://brandstetter.io/images/projects/site-amy-sat-web.webp)

## How Amy understands a mistake

An exercise is more than a question and an answer. Every step needs certain skills. Our compiler compares one step with the next and finds the skills behind it. We also described the typical mistakes, we called them traps, and linked them to skills. When a student falls into one, Amy knows what to teach.

The exercises can use variables instead of fixed numbers, so one exercise can become many.

## The company

We started in 2016 in the Flux accelerator in Auckland and grew to around 25 people across 5 continents, fully remote. I was responsible for the architecture of all products, and hired and mentored the tech team. I liked helping junior developers become senior ones.

In 2020, Open Polytechnic brought Amy into New Zealand classrooms.

In the end we couldn’t raise more money. In 2023 we switched Amy off. The website is still online.

**Project Link:** <https://www.amy.app/>\
**Company:** amy.app\
**My Job:** Co-founder and CTO\
**Team Members:** around 25\
**My Age:** 29-37

## Technologies Used

- TypeScript and React
- Node.js and Express
- Firebase with Firestore, for everything in real time
- PostgreSQL for search and statistics
- [KaTeX](https://katex.org/) to show formulas fast
- Stripe for payments and Mixpanel for product tracking

## Read more

- [AI maths tutor democratising education](https://futurefive.co.nz/story/kiwi-startup-spotlight-ai-math-tutor-democratising-education) (FutureFive)
- [AI for maths comes to the classroom](https://www.openpolytechnic.ac.nz/about-us/news-publications-and-research/news/open-polytechnic-and-jaipuna-partnership-brings-ai-for-maths-to-the-classroom/) (Open Polytechnic)
- [Meet Amy, the smart new face of education](https://interfaceonline.co.nz/2020/09/09/meet-amy-the-smart-new-face-of-education/) (Interface)
- [Amy in the IRCAI top 100](https://ircai.org/top100/entry/amy-app/) of AI solutions
