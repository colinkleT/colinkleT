# Hi, I'm Colin

In the summer of 2025, I started experimenting with Telegram bots and Zapier. All I wanted was a shortcut: send a message and have it land in my Notion to-do database. That one shortcut eventually grew into a network of automations hosted on n8n, which helped me automate increasingly complex everyday tasks.

In September 2026, I started using Grok Bot and gradually moved more of my day-to-day tasks over to it. What used to require building a dedicated workflow can now often be accomplished by talking to a bot, teaching it my preferences and explaining what I want to accomplish.

I'm a junior at MIT, and between classes, soccer, Greek life and student organizations, I'm constantly looking for ways to spend less time on tedious work. Since September 13, my Grok Bots have handled more than 12,000 messages across a team of specialists. The infrastructure I built before Grok Bot still does a lot of the work behind the scenes.

## What I've built

- **When Free.** I don't like the idea of people sending Calendly links. I'd rather send them a nicely formatted list of times that actually work for me. My bot accounts for travel time, meeting length, buffers and whether the meeting is in person or on Zoom, then gives me availability ready to forward.
- **Reading Library and article reader.** I taught the bot my interests through a series of questions; it curates a daily mix of news, technology, AI and robotics. I can open articles in a Grok chat, read them on screen or listen to them in a Grok voice on my way to class.
- **MIT Dining Digest.** It knows the food I like, reads the dining hall menus and sends me a recommendation telling me what is worth eating and where. I also use automations to order food and request a to-go box when I'll miss dinner at my fraternity.
- **Meeting recording pipeline.** My meeting recordings become structured notes with summaries, takeaways and action items using Grok.
- **Personal automation assistant.** The original to-do shortcut evolved into an assistant that understands text, voice notes and photos and helps with everyday administration.
- **Camel.** I built an event reporting app and helped build a searchable archive linking Camel's events and promotional emails.

## How I use Grok Bot today

**Chief of Staff** is the bot I talk to most. It handles everything from to-dos and scheduling to booking rooms, following up on tasks and coordinating projects. I've taught it how I work and what matters to me, so I spend less time explaining the same things.

Alongside it, I have specialist bots for travel, coursework, scheduling, reading, everyday administration, development and even a **Stylist** that sends me two outfit suggestions every morning based on my wardrobe.

For example, Grok Bot has helped me organize campus events from room booking through registration and follow-ups, manage a daily report of coursework deadlines, and put together a trip itinerary that maximized my time with friends.

## How I built it

I've used Claude Code, Grok, Cursor (I've since switched to Grok Build), and my Developer Grok Bot. I initially relied heavily on Claude's API, but I've shifted more of my workloads to Grok as its performance has improved over the last few months and its token costs have become much more attractive for my use cases. Grok now powers speech-to-text, text-to-speech, transcript processing and other parts of the stack.

**Tools:** Grok Bot · n8n · TypeScript · JavaScript · Python · Swift

## By the numbers

| As of December 2026 | |
|---|---|
| Grok Bot usage | 12,047 messages since September 13 |
| Grok Bot routines | 13 active, plus 7 custom skills |
| Lines of code | About 77,000 (excluding JSON, Markdown, lockfiles and personal data) |
| n8n workflows | 30 active, with 769 nodes |
| Tests | 58 test files in my main automation repository |
| Commits | 734 on the main branch of my main automation repository from August to November 2026 |

The code lives in private repositories. See [my projects portfolio](https://github.com/colinkleT/projects) for individual project write-ups and more examples of what my Grok Bots do, or read [the history of my workflows](https://github.com/colinkleT/projects/blob/main/HISTORY.md).
