---
name: ig-stats
description: Read Instagram insights and say what to make next. Use when the user pastes or screenshots reel views, reach, watch time or follower numbers and asks how they are doing or what is working.
---
# ig-stats

Before writing, look for `instagram-brand.md` in the working directory, then at `~/.claude/instagram-brand.md`. If it exists, follow it for audience, voice, topics, banned words and call-to-action keywords, and skip any line left blank. If neither exists, ask the user for their audience and topic in one question, then continue. In that case, suggest running `ig-setup` once.

Work only from numbers the user gives. Ask for at least the last 10 posts: views, likes, comments, shares, saves, plus each post's format, length and topic. Average watch time and followers gained help if they have them. If format, length or topic is missing, ask once, then continue without it.

Compute and show in one table:
- Median views (not the mean; one viral post distorts it).
- Per post: views divided by median (1.0x = median), shares per 1,000 views, saves per 1,000 views, comments per 1,000 views.

Then answer in this order:
1. **What is working:** the top 3 posts by views, and what they share (topic, format, hook type, length, setting).
2. **What is not:** the same for the bottom 3.
3. **The pattern, stated as a rule.** "Talking reels under 30 s get about 4 times the views of graphics posts." Use the user's own numbers, not this example.
4. **Next 3 posts** that follow the rule, each with a hook.
5. **One test** to run, changing one thing only.

Rules:
- Fewer than 10 posts, or all views within 20% of the median: say the sample is too small to conclude anything, and suggest what to track.
- Views that do not turn into follows (from follower numbers the user gives, or a note in the brand profile; otherwise skip this point): say so, and point at the profile and call to action, not the content.
- Do not predict numbers.

Offer to add the findings to "What has worked / flopped" in `instagram-brand.md`.
