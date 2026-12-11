# Human Copy

**Copy your readers believe a person wrote**

Everyone says AI copy is easy to spot because of em-dashes and words like "seamless". I counted, across 177 pages from Lovable, v0 and Bolt, 60 Claude Code pages, 596 established sites and 39 pages archived in 2021, before LLMs wrote anything.

Established sites use em-dashes about as often as AI pages (47% vs 51%). They use more "fast, simple and secure" lists (74% vs 65%). The usual advice is looking in the wrong place.

What actually gives AI pages away:

| Tell | AI pages | Established sites |
| --- | ---: | ---: |
| A "How it works" section | 26% of builder pages, 45% of Claude Code pages | 10% |
| "three" in the first 400 words | 57% of Claude Code pages | 6% |
| Barely says "we" or "our" (under 5 per 1,000 words) | 52% | 25% |
| No named customers, products or people | 31% | 14% |
| "Ready to…?" closing button | 28% of builder pages | 14% |

This skill teaches your agent those differences, and the persuasion research behind why they matter. When people think an emotional message was written by AI, they recommend the brand less and stay less loyal (Kirk and Givi, 2025). Concrete words raise satisfaction and spending (Packard and Berger, 2021).

It won't invent numbers, testimonials or urgency. If a fact is missing it writes `[NUMBER]` and asks you.

## Try it

```bash
mkdir -p ~/.claude/skills/human-copy
cp SKILL.md ~/.claude/skills/human-copy/
```

Then ask your agent:

- "Rewrite my landing page so it doesn't sound like AI"
- "Write a headline for my app from these customer reviews"
- "Check this launch email for AI tells"

Works with Claude Code and any agent that supports `SKILL.md` skills.

## Full Edition

Workflows to write a page from scratch, de-slop a draft with a tell count, generate and test headlines, mine the exact words your customers use, and write launch emails and posts. Plus every data table split by builder and Claude accents, a graded psychology reference, before-and-after examples and Claude Code slash commands.

Get it on Agensi: [Human Copy](https://www.agensi.io/r/KAYA?to=/skills/human-copy-copywriting-that-doesn-t-sound-like-ai&utm_source=github)

## The data

From my Slopcheck study, December 2026. Established sites come from curated galleries and are quality examples, not proven high-converters. The rates show how common a pattern is, not whether it converts.

Made by [Kaya Tan](https://kayatan.dev). MIT licence.
