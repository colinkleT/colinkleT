# Hi, I'm Colin

I'm a builder at MIT. I like turning everyday chores into software that just handles them, and over the last year that turned into a personal stack of AI automations and agents built on n8n, Telegram, Notion and Cloudflare. I also build tools for Camel.

The code lives in private repositories. This page is the tour: what each project does and how it's built, without the line-by-line code. For the full tour, with architecture diagrams and the story behind each project, see [my projects portfolio](https://github.com/colinkleT/projects).

## It started with one Telegram bot

At first there was a single bot. I'd text it, and it would file things in Notion. Then it learned to listen to voice notes, read photos, check my calendar and draft emails, and it grew into a sprawling n8n machine with dozens of workflows. Now a team of specialized Grok Bots does most of the day-to-day work, and many of those workflows run quietly behind them.

## What I've built

- **Meeting recording pipeline.** Meetings in, organized notes out. Recordings from Fireflies and Plaud become structured Notion pages. Grok 4.7 does the main transcript processing; Claude handles the Notion writes. 86 nodes, plus a 23-node sweeper that catches anything that slipped through.
- **When Free.** "When am I free?" answered properly. A Cloudflare Worker reads my Google Calendars, applies my scheduling rules, and replies in Telegram with free times I can forward. Grok rewords the answer when I tweak it.
- **Article reader and Reading Library.** Read with your eyes, listen with your ears, same word at the same time. A Cloudflare reader with an iPhone app reads articles aloud in a Grok voice while the current word is highlighted. A Reading Library bot posts a morning reading list with Listen links.
- **MIT Dining digest.** Lunch, decided by 11am. Every day it reads the menus of five MIT dining halls and picks out what's actually worth walking for, using Claude.
- **Notion and Telegram agent, and MCP Hub.** The original bot, all grown up. It takes text, voice notes (transcribed by Grok speech-to-text) and photos, then files or looks things up in Notion. The MCP Hub gives agents one toolbox for Notion, calendars, email and Drive. At 196 nodes, the agent is the biggest workflow I have.
- **Link Agent.** Brain-dump it, and it files it. Quick notes, voice notes and photos from Telegram get sorted into the right Notion database.
- **Email writer.** Sounds like me, waits for me. It drafts emails in my voice from a short request and never sends anything on its own.
- **Camel.** An event report app that turns a Camel event's attendance into a one-page report, and camel-hub, a searchable archive, built with teammates, that links every Camel event with the emails that promoted it.

## Where Grok shows up

- **Grok speech-to-text** transcribes my Telegram voice notes.
- **Grok text-to-speech** reads articles aloud and turns long answers into Telegram voice messages.
- **Grok 4.7** does the main processing in the meeting pipeline.
- **Grok** words my When Free replies and sorts my outgoing texts so my texting assistant can learn my style.

## Tech stack

n8n · Telegram · Notion · Cloudflare Workers and D1 · Google Calendar, Sheets and Drive · Supabase · GitHub Actions · Swift / Capacitor (iOS) · TypeScript, JavaScript, Python · Grok (xAI) and Claude

## By the numbers

| | |
|---|---|
| Private repositories | 5 of my own, plus the Camel site repository I collaborate on |
| Lines of code | about 77,000 (cloc; excludes JSON, Markdown, lockfiles and personal data files) |
| By language | JavaScript 44,700 · TypeScript 10,600 · Python 10,600 · Swift 3,900 · HTML 2,600 · SQL 1,900 · CSS 1,400 |
| n8n workflows | 30 active (35 not archived), 769 nodes in the active workflows |
| Tests | 58 test files in the main automation repository |
| Commits | 734 on the main branch of the main automation repository (Aug to Nov 2026) |
