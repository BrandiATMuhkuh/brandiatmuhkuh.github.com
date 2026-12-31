---
title: "Howie Systems – Jürgen Brandstetter, PhD"
description: "Howie Systems: an AI knowledge platform for architecture, engineering and construction. I was head of engineering and built the agent harness."
url: https://brandstetter.io/projects/howie/
---

![Howie website: The AI Brain for the Built World](https://brandstetter.io/images/projects/site-howie-web.webp)

# Howie Systems

An AI brain for construction and real estate data. I was head of engineering.

**TL;DR:** Architects can’t find things in their own archives. I led engineering and built the system that indexes hundreds of thousands of files, drawings included, so that people can simply ask.

[Howie](https://howie.systems/) is a start-up from Vienna, founded in 2024 by the architect Ewa Lenart. Architecture and construction firms have decades of knowledge in drawings, reports, photos and emails, but nobody can find it again. Howie connects those files, so that people can simply ask.

I was head of engineering and built the agent harness: the part that lets an AI search a company’s files, read what it finds and answer. I also hired and trained the team.

[Video: Ewa Lenart presents Howie at NXT DEV 2025](https://www.youtube.com/watch?v=dO54qtRV0Yc)

Ewa Lenart, the founder, presents Howie at NXT DEV 2025. This is a short teaser; the [full talk](https://nxtaec.com/video/ai-knowledge-retrieval-in-minutes-the-new-norm-for-aec-firms-ewa-lenart-howie/) is at AEC Magazine.

## What I built

- An agentic search over terabytes of confidential drawings and PDFs.
- Half a million embeddings, made with a vision embedding model. It looks at the page itself, because a drawing says little as plain text.
- The import from Google Drive, SharePoint and the file servers in the office, for many customers side by side.

## What was hard

**Access rights.** Not everyone in a company may see every file, so the search has to respect the rights of each employee. One customer had 200,000 files on SharePoint and another million on a file server. It took about a week to sync them all.

**Size.** A PDF can have 2,000 pages, some of them in A0. A presentation can have 4 GB, with videos inside, and the usual converters sometimes crashed. So I cut big files into small pieces, such as single slides, and processed each piece on its own. I call it “infinite or zero”: the processing scales up when a lot of files come in, and back down when they’re done.

**Secrecy.** Some projects are secret, so architecture studios want the system in their own private cloud.

**Project Link:** <https://howie.systems/>\
**Company:** Howie Systems\
**My Job:** Head of Engineering\
**My Age:** 38-39

## Technologies Used

- TypeScript and Next.js
- [Supabase](https://supabase.com/) (PostgreSQL) with [pgvector](https://github.com/pgvector/pgvector) for the search
- Cohere Embed v4 as vision embedding model
- [Vercel AI SDK](https://ai-sdk.dev/) and [Mastra](https://mastra.ai) for the agents
- Azure OpenAI

## Read more

- [Howie raises €600,000, led by Pi Labs](https://www.vestbee.com/insights/articles/howie-systems-secures-600k) (Vestbee)
- [A six-figure investment from Dar Ventures](https://www.vestbee.com/insights/articles/howie-secures-six-figure) (Vestbee)
- [Meet Howie and Ewa Lenart](https://www.youtube.com/watch?v=gF7QJ5dpdfM) (Trending Topics, podcast)
