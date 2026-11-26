# instagram-skills

Eleven skills that make Claude a working Instagram assistant: hooks, reel scripts,
captions, carousels, plans, replies, DM texts, profile audits, stats and reuse.

| Skill | What it does |
|---|---|
| ig-setup | One-time interview. Writes `~/.claude/instagram-brand.md`, which the others read |
| ig-hook | 10 opening lines, each a different type |
| ig-reel | A timed script: what to say, what is on screen, what to film |
| ig-caption | Caption and 5-8 hashtags. Optional YouTube Shorts version |
| ig-carousel | Slide-by-slide plan |
| ig-plan | Weekly content plan with hooks |
| ig-reply | Draft replies to comments and DMs |
| ig-dm | The automatic DM for a comment keyword (1,000-character limit) |
| ig-profile | Bio and profile audit with three rewrites |
| ig-stats | Reads your numbers and says what to make next |
| ig-repurpose | One reel into YouTube, LinkedIn, X and a carousel |

## Install

Download this repo, copy the folders in `skills/` into `~/.claude/skills/`
(Claude Code or the Claude desktop app), then start a new session.

```bash
git clone https://github.com/m6646430-jpg/instagram-skills.git
mkdir -p ~/.claude/skills && cp -R instagram-skills/skills/* ~/.claude/skills/
```

## Use

Start with "set up my Instagram brand". After that, ask in plain words:
"write a reel about X", "caption for this video", "what should I post this week",
"here are my last 10 reels, what is working".

## What these skills will not do

- Invent numbers, results or personal stories. Missing numbers are left as `[your number]`.
- Post, send or change anything on your account unless you ask for that action.
- Promise growth.

Made by [@heymahesh.ai](https://www.instagram.com/heymahesh.ai/). Free to use and change.
