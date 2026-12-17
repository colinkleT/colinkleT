# Hi, I'm Colin

I'm a builder at MIT. I like turning everyday chores into software that just handles them, and over the last year that turned into a personal stack of AI automations and agents built on n8n, Telegram, Notion and Cloudflare. I also build tools for Camel.

The code lives in private repositories. This page is the tour: what each project does and how it's built, without the line-by-line code. For the full tour, with architecture diagrams and the story behind each project, see [my projects portfolio](https://github.com/colinkleT/projects).

## It started with one Telegram bot

At first there was a single bot. I'd text it, and it would file things in Notion. Then it learned to listen to voice notes, read photos, check my calendar and draft emails, and it grew into a sprawling n8n machine with dozens of workflows. Now a team of specialized Grok Bots runs most of my day, and many of those workflows work quietly behind them. The whole story, era by era, is in [the history of my workflows](https://github.com/colinkleT/projects/blob/main/HISTORY.md).

## How I built it

I didn't write all of this by hand, and I didn't write it with just one tool either. Early on, I built the scripts and workflows with a mix of Claude Code and Grok.

When Grok Bot came out, I made a Grok Bot called **Developer** and connected it to my GitHub, and it wrote a lot of these scripts too. I also got a Cursor premium plan, and used Cursor and Grok Bot to build the rest.

Along the way I started moving a lot of my n8n and Telegram workflows onto Grok Bot, because it just made more sense: a set of specialized bots, each with its own job, instead of one giant workflow trying to do everything.

I've also downloaded Grok Build, but I haven't explored it as much as I'd like yet. It's next on my list.

## What I've built

- **Meeting recording pipeline.** Meetings in, organized notes out. Recordings from Fireflies and Plaud become structured Notion pages. Grok 4.7 does the main transcript processing; Claude handles the Notion writes. 86 nodes, plus a 23-node sweeper that catches anything that slipped through.
- **When Free.** "When am I free?" answered properly. A Cloudflare Worker reads my Google Calendars, applies my scheduling rules, and replies in Telegram with free times I can forward. Grok rewords the answer when I tweak it.
- **Article reader and Reading Library.** Read with your eyes, listen with your ears, same word at the same time. A Cloudflare reader with an iPhone app reads articles aloud in a Grok voice while the current word is highlighted. A Reading Library bot posts a morning reading list with Listen links.
- **MIT Dining digest.** Lunch, decided by 11am. Every day it reads the menus of five MIT dining halls and picks out what's actually worth walking for, using Claude.
- **Notion and Telegram agent, and MCP Hub.** The original bot, all grown up. It takes text, voice notes (transcribed by Grok speech-to-text) and photos, then files or looks things up in Notion. The MCP Hub gives agents one toolbox for Notion, calendars, email and Drive. At 196 nodes, the agent is the biggest workflow I have.
- **Link Agent.** Brain-dump it, and it files it. Quick notes, voice notes and photos from Telegram get sorted into the right Notion database.
- **Email writer.** Sounds like me, waits for me. It drafts emails in my voice from a short request and never sends anything on its own.
- **Camel.** An event report app that turns a Camel event's attendance into a one-page report, and camel-hub, a searchable archive, built with teammates, that links every Camel event with the emails that promoted it.

## Models and tools

Two AI families do the work inside these projects. **Grok** listens (speech-to-text for my Telegram voice notes), talks (text-to-speech for article audio and Telegram voice replies), does the main processing in the meeting pipeline (Grok 4.7), words my When Free replies, and sorts my outgoing texts so my texting assistant can learn my style. **Claude** runs most of the agents, writes the email drafts and meeting-page updates, and picks the dining highlights.

For building, I used Claude Code, Grok, Cursor and my Developer Grok Bot.

**Stack:** n8n · Telegram · Notion · Cloudflare Workers and D1 · Google Calendar, Sheets and Drive · Supabase · GitHub Actions · Swift / Capacitor (iOS) · TypeScript, JavaScript, Python · Grok (xAI) and Claude

## By the numbers

| | |
|---|---|
| Private repositories | 5 of my own, plus the Camel site repository I collaborate on |
| Lines of code | about 77,000 (cloc; excludes JSON, Markdown, lockfiles and personal data files) |
| By language | JavaScript 44,700 · TypeScript 10,600 · Python 10,600 · Swift 3,900 · HTML 2,600 · SQL 1,900 · CSS 1,400 |
| n8n workflows | 30 active (35 not archived), 769 nodes in the active workflows |
| Tests | 58 test files in the main automation repository |
| Commits | 734 on the main branch of the main automation repository (Aug to Nov 2026) |
