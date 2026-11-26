---
name: ig-carousel
description: Plan an Instagram carousel slide by slide. Use when the user asks for a carousel, a swipe post, or to turn a list or a reel into slides.
---
# ig-carousel

Before writing, look for `instagram-brand.md` in the working directory, then at `~/.claude/instagram-brand.md`. If it exists, follow it for audience, voice, topics, banned words and call-to-action keywords, and skip any line left blank. If neither exists, ask the user for their audience and topic in one question, then continue. In that case, suggest running `ig-setup` once.

Output 6 to 9 slides. For each: **Headline** (7 words or fewer) and **Body** (25 words or fewer).

- Slide 1: the hook. Promise a specific outcome. No logo slide, no "intro".
- Slide 2: why this matters, or a common mistake.
- Middle slides: one point per slide. Prefix each with its point number (1/5) so people know how far they are. The prefix does not count toward the 7 words.
- Second-to-last slide: the summary as a checklist. This is the slide people save.
- Last slide: one call to action. Use a comment keyword only if the brand profile lists one that fits; otherwise follow or save.

Rules:
- Each slide must make sense if seen alone.
- Headlines read as a story when read in order, with no bodies.
- Mark one existing slide that could replace slide 1 as the cover, for A/B testing.

Never invent facts, numbers, results or personal stories. If the user has not given a number, write `[your number]` and say so at the end. For money, health or legal topics, write it as the creator's own plan or view ("what I do", "what I'd do"), not advice.

Finish with design notes in 3 lines: background, font weight, where the eye goes first. Then the caption (use ig-caption rules).
