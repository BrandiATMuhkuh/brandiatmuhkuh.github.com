---
title: "Callgeist – Jürgen Brandstetter, PhD"
description: "An open-source MCP server that keeps your AI apps independent of one vendor. Build with one AI, open in another."
url: https://brandstetter.io/projects/callgeist/
---

![Callgeist logo: a ghost on the telephone](https://brandstetter.io/images/projects/callgeist-web.webp)

# Callgeist

Build an app with one AI and open it in another.

AI assistants can now build small apps for you: a dashboard, a form, a report. Claude calls them artifacts. But an app you make in one assistant usually stays there.

I also noticed that MCP Apps, the open standard for apps inside an AI chat, can’t use tools from other MCP servers. Claude artifacts can. So I built [Callgeist](https://www.callgeist.com/): an MCP proxy that also stores and serves your apps.

[Video: Your artifacts belong to you, not to one AI](https://www.youtube.com/watch?v=6mdeWEkCxEk)

## What it does

You add one link to your AI, and connect your other MCP servers, such as Linear, Notion, Stripe or Xero, to Callgeist. Then you ask the AI for an app, and the app can use tools from all of them.

The app is saved in Callgeist, not in the chat. You can open it in Claude, ChatGPT, Codex, Cursor and VS Code, or on the website. If you switch to another AI, your apps and your connections are still there.

![Callgeist website: Stripe, Xero and other MCP servers connect through Callgeist to an app that opens in Claude, ChatGPT, Codex or Cursor](https://brandstetter.io/images/projects/site-callgeist-web.webp)

## How it works

- Callgeist is the only MCP server the AI has to know. It passes each call on to the right server.
- The AI doesn’t get a list of every tool of every server, because that would fill its context. It gets a small, fixed set: one tool searches, another one runs what it found.
- The AI never handles API keys. You enter them on the website, and they are stored encrypted.
- You log in with a passkey or an account key, without an email address or a password.
- It’s written in TypeScript on Bun, without a web framework, and keeps its data in one SQLite file.

## What was hard

The same app doesn’t look the same in Claude and in ChatGPT, so I check features by hand in both. Login took work too, because each AI client connects in a slightly different way.

Coding agents wrote almost all of the code. I made the design decisions and reviewed the work. Type checks, linting and a smoke test run on every deploy.

## Where it is now

Callgeist went live in December 2026. It’s an alpha version, free to use and open source under the MIT licence. You can also run it on your own server.

It only connects to remote MCP servers, not to ones that run on your computer. Next, I want people to be able to share an app that then runs with each user’s own servers.

[Try Callgeist](https://www.callgeist.com/) or [read the code on GitHub](https://github.com/BrandiATMuhkuh/callgeist).

**Project Link:** <https://www.callgeist.com/>\
**My Job:** Everything, with coding agents\
**Team Members:** 1\
**My Age:** 40

## Technologies Used

- TypeScript on [Bun](https://bun.sh/)
- SQLite as database
- [MCP](https://modelcontextprotocol.io) and MCP Apps
- Passkeys for the login
