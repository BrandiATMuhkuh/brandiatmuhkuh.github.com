---
title: "Translucent – Jürgen Brandstetter, PhD"
description: "AI agents that do the month-end close for finance teams on Xero and QuickBooks. Built on Mastra."
url: https://brandstetter.io/projects/translucent/
---

![Translucent website](https://brandstetter.io/images/projects/site-translucent-web.webp)

# Translucent

AI agents that do the month-end close for finance teams on Xero and QuickBooks.

Translucent began in 2022 as accounting software for businesses with more than one entity. More than 15,000 businesses have used it. I’ve been the CTO since March 2026.

My job has two parts: change how the tech team works, and build an AI agent for the customers.

## A tech team that works with AI

I moved the team to AI tools. Coding agents do much of the work in parallel, in an agent factory, and the engineers steer and review.

## An AI agent for the customers

The agent and its harness are built on [Mastra](https://mastra.ai), an open-source TypeScript framework. I had followed Mastra since its launch on Hacker News and suggested it for Translucent.

[Video: VAT return review in Translucent](https://www.youtube.com/watch?v=uiZDvPLVdrU)

A short demo (79 seconds): the agent reviews a UK VAT return from Xero and groups its findings by what to do next. Nothing changes in Xero until a person approves it.

[Video: Building a Custom Factory in Mastra](https://www.youtube.com/watch?v=8SkQpFqIPIQ)

In this live workshop from November 2026, Translucent’s CEO Deane Barton and I show how it works: a VAT return review, and payroll journals that an accountant approves.

## What’s in the harness

- **An accounting agent factory.** Every chat is a job on a board, with a deadline, a state and an owner.
- **Workspaces.** Several people can work in the same job and approve its steps.
- **Tools.** One agent does more than 20 accounting tasks, with 60–70 tools that read and write. The tools do the calculations. The agent decides what to do and asks when evidence is missing.
- **Coding.** The agent can write and run code in an isolated sandbox.
- **Artifacts.** The agent makes files and small apps that people can keep and use.
- **MCP.** An MCP server opens the tools to Claude and other AI clients.
- **Evals.** They check every model and prompt change before it goes live.

As I say in [Mastra’s case study about Translucent](https://mastra.ai/customers/translucent): “The agent does the judgment, but it doesn’t do the mathematics.” The case study tells the full story.

## Tech experiment: an agent that sees the page

It annoys me a bit that the agents on most websites have no idea what I see on the page. They usually can’t move around it or open the settings either. That’s exactly what I expect from them, so I made this demo to show how it could look.

[Video: Agents that see and drive the page](https://www.youtube.com/watch?v=ZX4-PpPqBqM)

The agent knows what you see and do in the app, takes you to the right page and helps you find things like settings. It’s a tech demo.

**Project Link:** <https://www.translucent.io/>\
**Company:** Translucent\
**My Job:** CTO\
**My Age:** 39-40

## Technologies Used

- [Mastra](https://mastra.ai) as agent framework
- TypeScript
- Decision models (Jev), so that the same books always give the same answer
- [MCP](https://modelcontextprotocol.io) with OAuth, to open the tools to other AI clients
- Kubernetes to scale the agent workflows
