# AI use at Bearing

_Last reviewed Dec 2026_

## Overview

LLMs are powerful tools that can help us move faster & ship higher quality work, but we also need to take care to avoid falling into common pitfalls.

They're great for:

- Rapidly onboarding to a codebase by getting a high-level overview and then asking questions until you understand the part you're working on
- Checking across a codebase for similar patterns for refactoring
- Rapidly prototyping different approaches to a problem (whether UI or backend logic), to see which is best to pursue further
- Helping debug niche errors

Pitfalls we see other organisations falling into:

- Shipping features they don't understand
- AI dev optimising on one dimension at the expense of others (e.g. a laser focus on performance that makes the whole system brittle)
- Sending AI-written essays when a few sentences would have sufficed

## Big picture approach

LLMs are tools only, and whoever's wielding a tool retains responsibility for their output.
We don't let AI tooling ship to prod, we don't let it make architectural or infrastructure decisions, and we don't replace our thinking with it.

This means:

- As a developer, you're encouraged to use LLMs to work faster, but you must review & understand every line, and we expect you to be refactoring the produced code (if not, then you probably haven't read it closely enough)
- Because we can work faster now, our standards are higher - more UI polish, more edge cases considered and handled, and more robust software overall.
- All internal & external comms must be in our own words.
  - When receiving an AI essay, it's not clear whether the sender actually understands and means every point that they sent, or if they haven't checked it at all. Rewriting into your own words at a minimum ensures you've read it thoroughly, and you should be able to compress a lengthy screed into the key points that others need to know (our writing is much higher information density than LLM writing).
  - It's acceptable in some contexts to send AI text to someone if you clearly preface "Claude suggests:", so they know to skim-read it, rather than paying close attention as normal.
- We constantly strive for simplicity. LLMs love to overcomplicate code, but complexity is the enemy in software development. You can't just prompt your way to good code, as the AI doesn't know what it looks like, so it's important to hone your taste & keep pushing towards simpler & clearer code with every feature.
- When you find new practices, share them with the team. We're always looking to improve in the big (frameworks and tools) and the small (utility functions). Many other developers have overly complex software stacks and tooling, and they move slowly as a result. We've curated our stack & approach to prioritise simplicity, and will continue to keep pushing the boundaries here.

## Little things

There's some small points to focus on too:

- No user-facing AI text in software that we build. It's noticeable and makes the software feel lower quality
- No AI comments - they're typically both verbose & obvious. Write them yourself from an understanding of the code.
  - Instruct your AI to not write any comments at all.
- Set AI models to not train on your data. It's typically opt-out, so ensure that you set this before using any AI tool.
- Our primary AI coding tool is Claude, but we're open to moving to GPT or Gemini if they get better; as at late 2026 Claude seems like strongly the best choice.
  - For clients with specific DPA commitments, we must use only the tools allowed on their projects.

## Opsec

- Use only models from mainstream & reputable providers. We don't use abliterated open-source models, or models from untrusted providers, as malicious behaviour can we baked into the weights.
- No sending passwords or API keys etc to an AI model. This is like all other tools, where we wouldn't send these in plain text in Slack for example.
- AI dev tooling must be sandboxed; it can't have unrestricted access to your machine, as that's too high-risk to allow.
