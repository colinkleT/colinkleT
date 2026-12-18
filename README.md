# Hi, I'm Colin

In the summer of 2025, I started experimenting with Telegram bots and Zapier. All I wanted was a shortcut: send a message and have it land in my Notion to-do database. That one shortcut eventually grew into a network of automations hosted on n8n, connecting my calendars, email, Notion, meeting recordings and more.

In September 2026, I started using Grok Bot and gradually moved more of my day-to-day tasks over to it. What used to require building a dedicated workflow can now often be accomplished by talking to a bot, connecting the right accounts and teaching it my preferences.

I'm a junior at MIT, and between classes, soccer, Greek life and student organizations, I'm constantly looking for ways to spend less time on tedious work. Since September 13, my Grok Bots have handled more than 12,000 messages across a team of specialists. The infrastructure I built before Grok Bot still does a lot of the work behind the scenes.

## What I've built

- **When Free.** I don't like sending people Calendly links. I'd rather send them a nicely formatted list of times that actually work for me. My bot reads my calendars, accounts for travel time, meeting length, buffers and whether the meeting is in person or on Zoom, and gives me availability ready to forward.
- **Reading Library and article reader.** I taught the bot my interests through a series of questions; it curates a daily mix of news, technology, AI and robotics. I can open articles in a Grok chat through a webhook, read them on screen or listen to them in a Grok voice on my way to class.
- **MIT Dining Digest.** It knows the food I like, reads the dining hall menus and sends me a Telegram message telling me what is worth eating and where. I also use automations to order food and request a to-go box when I'll miss dinner at my fraternity.
- **Meeting recording pipeline.** Recordings from Fireflies and Plaud become structured Notion pages with summaries, takeaways and action items. Grok 4.7 handles transcript processing, and a separate sweeper catches missed recordings.
- **Telegram assistant and MCP Hub.** The original to-do shortcut evolved into an assistant that understands text, voice notes and photos. It can search or update Notion and use a shared set of tools for calendars, email and Drive.
- **Camel.** I built an event reporting app and helped build a searchable archive linking Camel's events and promotional emails.

## How I use Grok Bot today

**Chief of Staff** is the bot I talk to most. It handles everything from to-dos and scheduling to booking rooms, tracking replies and coordinating projects. When another bot needs something from me, I can address its questions with Chief of Staff instead of juggling conversations.

Alongside it, I have specialist bots for travel, coursework, expenses, scheduling, reading, texting, development and even a **Stylist** that sends me two outfit suggestions every morning based on my wardrobe.

For example, Grok Bot has helped me organize campus events from room booking through registration and follow-ups, manage a daily report of coursework deadlines, and plan a trip around the dates and cities where my friends will be traveling.

## How I built it

I used Claude Code, Grok, Cursor and my own Developer Grok Bot connected to GitHub. I initially relied heavily on Claude's API, but I've shifted more of my workloads to Grok as its performance has improved over the last few months and its token costs have become much more attractive for my use cases. Grok now powers speech-to-text, text-to-speech, transcript processing and other parts of the stack.

**Stack:** Grok Bot · n8n · Telegram · Notion · Cloudflare Workers and D1 · Google Calendar, Sheets and Drive · Supabase · GitHub Actions · Swift / Capacitor (iOS) · TypeScript, JavaScript and Python

## By the numbers

| As of December 2026 | |
|---|---|
| Grok Bot usage | 12,047 messages since September 13 |
| Grok Bot routines | 13 active, plus 7 custom skills |
| Private repositories | 5 of my own, plus the Camel site repository I collaborate on |
| Lines of code | About 77,000 (excluding JSON, Markdown, lockfiles and personal data) |
| n8n workflows | 30 active, with 769 nodes |
| Tests | 58 test files in my main automation repository |
| Commits | 734 on the main branch of my main automation repository from August to November 2026 |

The code lives in private repositories. See [my projects portfolio](https://github.com/colinkleT/projects) for architecture diagrams, individual project write-ups and more examples of what my Grok Bots do, or read [the history of my workflows](https://github.com/colinkleT/projects/blob/main/HISTORY.md).
