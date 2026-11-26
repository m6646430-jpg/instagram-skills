---
name: ig-repurpose
description: Turn one Instagram reel into posts for other platforms. Use when the user wants to reuse a reel on YouTube Shorts, LinkedIn, X or as a carousel.
---
# ig-repurpose

Before writing, look for `instagram-brand.md` in the working directory, then at `~/.claude/instagram-brand.md`. If it exists, follow it for audience, voice, topics, banned words and call-to-action keywords, and skip any line left blank. If neither exists, ask the user for their audience and topic in one question, then continue. In that case, suggest running `ig-setup` once.

From one reel script or video, produce:

1. **YouTube Shorts:** title under 60 characters, written as a phrase someone would search. 2-3 line description. Use the hashtags from the reel's caption if given, minus any the brand profile bans; otherwise write 5-8 using ig-caption rules. Add one more hashtag that matches the title's search phrase. If the user gave a link, put it in the description.
2. **LinkedIn post:** 120-180 words. First line is a statement, not a question. Short paragraphs. One lesson, taken from the script, not added. If the script is an offer and has no lesson, describe the offer instead. At most 3 hashtags, not counted in the word limit. Written, not spoken, voice.
3. **X post:** under 270 characters, plus an optional 3-post thread, each post under 270 characters.
4. **Carousel outline:** 6-7 slides, headlines and bodies only (ig-carousel rules, without the design notes and caption).

Rules:
- Change the opening for each platform. Do not paste the reel hook everywhere.
- Remove "comment KEYWORD" where the platform has no bot; replace it with: YouTube "subscribe for part 2", LinkedIn "message me", X "reply".
- Keep names, handles and banned words consistent with the brand profile.

Never invent facts, numbers, results or personal stories. If the user has not given a number, write `[your number]` and say so at the end. For money, health or legal topics, write it as the creator's own plan or view ("what I do", "what I'd do"), not advice.
