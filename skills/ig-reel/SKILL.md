---
name: ig-reel
description: Write a shootable Instagram reel script with timings, spoken lines and on-screen text. Use when the user asks for a reel script, a short video script, or to turn notes or an article into a reel.
---
# ig-reel

Before writing, look for `instagram-brand.md` in the working directory, then at `~/.claude/instagram-brand.md`. If it exists, follow it for audience, voice, topics, banned words and call-to-action keywords, and skip any line left blank. If neither exists, ask the user for their audience and topic in one question, then continue. In that case, suggest running `ig-setup` once.

If no length is given, write 30 seconds without asking.

Output a table the creator can read while filming:

| Time | Say | On screen |
|---|---|---|

Structure:
- 0-3 s: the hook, 8 words or fewer. Text on screen from the first frame.
- 3-6 s: why the viewer should stay ("3 things, the last one got me the interview").
- Middle: one idea per beat, each 4-8 seconds. Numbered if it is a list.
- Last 4 s: the call to action. One type per reel: follow, or comment a keyword, or save. Never three.

Rules:
- Spoken pace is about 2.5 words per second. A 30 s reel is 70-80 words. Count them and print the count.
- Short sentences. Words the creator would say out loud.
- On-screen text is 6 words or fewer per beat and is not a copy of the spoken line.
- If the reel uses a comment keyword, say it twice: once near the start, once at the end. That still counts as one call to action.
- Use a comment keyword only if the brand profile lists one that fits the topic, and promise only what that keyword sends. If you cannot tell what a keyword sends, ask. If none fits, use follow.
- A placeholder such as `[your number]` counts as one word.
- One reel, one idea. If the notes contain three ideas, write one and list the other two as "next reels".

Never invent facts, numbers, results or personal stories. If the user has not given a number, write `[your number]` and say so at the end. For money, health or legal topics, write it as the creator's own plan or view ("what I do", "what I'd do"), not advice.

After the table, add:
- **Shots:** what the camera sees for each beat (face, screen recording, b-roll).
- **Check before filming:** every number or claim that needs verifying.
